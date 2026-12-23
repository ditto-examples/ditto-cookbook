# DQL Behavior

How DQL statements behaved when we ran them: which tables and statements of the guide held, what statements without `WHERE`, mismatched arguments, user input embedded in a statement, and `USE IDS` do, how values of different types compare and sort, how integers, floats, and strings behave, how document IDs and field names are compared, which plans the planner chose, and how long conditions and `ANY` behave. How each SDK stores the values of its language is on the page of that SDK: [Flutter](flutter-sdk.md), [JavaScript](javascript-sdk.md), [Kotlin](kotlin-sdk.md), or [Swift](swift-sdk.md). How the tests were run, and what they did not cover, is described in [How We Tested](how-we-tested.md). The rules that follow from these observations are in [Parameters and Literals](../../best-practices/dql.md#parameters-and-literals), [MISSING and NULL](../../best-practices/dql.md#missing-and-null), [ORDER BY](../../best-practices/dql.md#order-by), [Filtering by Membership](../../best-practices/dql.md#filtering-by-membership), [UPDATE](../../best-practices/dql.md#update), [Document IDs](../../best-practices/data-modeling.md#document-ids), [Keep type declarations consistent](../../best-practices/data-modeling.md#keep-type-declarations-consistent), [Index Usage Rules](../../best-practices/indexing-and-performance.md#index-usage-rules), and [Composite indexes and key order](../../best-practices/indexing-and-performance.md#composite-indexes-and-key-order).

**In brief**

- The DQL tables of the guide held: MISSING and NULL, conflict policies, `UPDATE` errors, map writes, strict mode, subscription errors, joins, `RETURNING`, document IDs, and the `ADVISE` output ([The single-store DQL tables of the guide held](#the-single-store-dql-tables-of-the-guide-held), [JOIN, RETURNING, document ID, and timestamp statements of the guide held](#join-returning-document-id-and-timestamp-statements-of-the-guide-held), [ADVISE returned the documented output](#advise-returned-the-documented-output)).
- The functions behaved as [DQL Functions and Operators](../dql-functions.md) describes, also where the reference says that a function raises an error and it returned MISSING instead; `tz_offset` with `'TZN'` returns the offset of 1970-01-01 ([The function rules of DQL Functions and Operators held](#the-function-rules-of-dql-functions-and-operators-held)).
- User input embedded in a statement as a literal changed a `SELECT` and a `DELETE` to match every document, while the same input passed as an argument matched none ([User input embedded in a statement changes what it matches](#user-input-embedded-in-a-statement-changes-what-it-matches)).
- Mistakes in a statement often give no error: `UPDATE`, `DELETE`, and `EVICT` without `WHERE` change every document, and a single value passed to `IN :ids` matches nothing ([Statements without WHERE change every document](#statements-without-where-change-every-document), [Wrong argument types fail silently](#wrong-argument-types-fail-silently)).
- `DELETE` and `EVICT` with `USE IDS` remove exactly the listed documents, with and without a `WHERE` clause ([DELETE and EVICT with USE IDS remove the listed documents](#delete-and-evict-with-use-ids-remove-the-listed-documents)).
- A comparison between values of different types is MISSING, strings sort by code point, and `DESC` puts missing and `null` values first ([Comparisons across types are MISSING, and strings sort by code point](#comparisons-across-types-are-missing-and-strings-sort-by-code-point), [Descending order puts missing and null first](#descending-order-puts-missing-and-null-first)).
- Rows with equal sort keys come back in ascending `_id` order, also with `DESC`. `OFFSET` pages repeat a row after an insert, and keyset pages do not ([Rows with equal sort keys come back in _id order](#rows-with-equal-sort-keys-come-back-in-_id-order), [OFFSET pages repeat rows after inserts, and keyset pages do not](#offset-pages-repeat-rows-after-inserts-and-keyset-pages-do-not)).
- The integer `1` and the float `1.0` are equal in `WHERE`, `GROUP BY`, and `COUNT(DISTINCT ...)`, but `SELECT DISTINCT` still returns both ([Integers and floats form one group, but SELECT DISTINCT returns both](#integers-and-floats-form-one-group-but-select-distinct-returns-both)).
- A doubled apostrophe and a backslash both escape an apostrophe in a single-quoted string, and an unrecognized backslash escape loses its backslash without an error ([Unrecognized backslash escapes lose the backslash without an error](#unrecognized-backslash-escapes-lose-the-backslash-without-an-error)).
- Document IDs and field names are compared by type and exact code points, without Unicode normalization, and a string ID can have at most 254 bytes. Names are case-sensitive, and most keywords are accepted as bare names ([Document IDs compare by type and exact value](#document-ids-compare-by-type-and-exact-value), [Field names can contain dots and backticks, or be empty](#field-names-can-contain-dots-and-backticks-or-be-empty), [Names are case-sensitive, and most DQL keywords are accepted as bare names](#names-are-case-sensitive-and-most-dql-keywords-are-accepted-as-bare-names)).
- `EXPLAIN` runs no statement, while `PROFILE` runs it ([EXPLAIN runs no statement, and PROFILE runs it](#explain-runs-no-statement-and-profile-runs-it)).
- The conditions of the Index Usage Rules table produced the plans that the table lists, and a condition that matched most documents was no faster through an index than a collection scan ([The conditions of the Index Usage Rules table produced the plans it lists](#the-conditions-of-the-index-usage-rules-table-produced-the-plans-it-lists)).
- Queries through composite indexes, with descending keys, projected fields, ranges, and the constant on the left of a comparison, returned the right rows in the right order ([Index plans returned the right rows in the right order](#index-plans-returned-the-right-rows-in-the-right-order)).
- With strict mode on, queries do not use secondary indexes, while ID lookups and `COUNT(*)` keep their plans and `ADVISE` suggests nothing ([With strict mode on, the planner does not use secondary indexes](#with-strict-mode-on-the-planner-does-not-use-secondary-indexes)).
- A field written with different type declarations holds two values, and which one a query returns depends on its declaration; the index results did not change ([Mixed type declarations change what a query reads, not the index results](#mixed-type-declarations-change-what-a-query-reads-not-the-index-results)).
- An index that was created on an empty collection with SDK 5.0.3 and migrated by 5.1.0 is broken, and later releases do not repair it ([An index broken by the migration to 5.1.0 stays broken on later releases](#an-index-broken-by-the-migration-to-510-stays-broken-on-later-releases)).
- `OR` and `AND` chains of 50,000 terms worked, conditions fail at 100 levels of parentheses, and `ANY` and `EVERY` work over parameter arrays, literal arrays, and array fields ([Conditions fail at 48 to 98 levels of nesting](#conditions-fail-at-48-to-98-levels-of-nesting), [ANY and EVERY work over parameters, literal arrays, and array fields](#any-and-every-work-over-parameters-literal-arrays-and-array-fields)).
- Date functions return MISSING, without an error, for JavaScript dates formatted with `toString()`, `toLocaleString()`, `toUTCString()`, or `toDateString()`, also when the string names a zone; they read the `toISOString()` form and epoch milliseconds ([Date functions read only the ISO 8601 and epoch-millisecond forms of a JavaScript date](#date-functions-read-only-the-iso-8601-and-epoch-millisecond-forms-of-a-javascript-date)).
- `char_length` counts code points, and an unpaired surrogate in a string argument can change when it is stored: in JavaScript, it merged with the next character into another one, without an error ([char_length counts code points, and JavaScript damages lone surrogates](#char_length-counts-code-points-and-javascript-damages-lone-surrogates)). How each SDK stores the values of its language is on the SDK pages: [Flutter SDK Behavior](flutter-sdk.md), [JavaScript SDK Behavior](javascript-sdk.md), [Kotlin SDK Behavior](kotlin-sdk.md), and [Swift SDK Behavior](swift-sdk.md).

## DQL Tables and Statements That Held

### The single-store DQL tables of the guide held

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | Eleven checks on one device without sync. Each ran the statements behind the tables and statements listed below and compared every result with them |

Every row of the following tables and statements held:

| Section | What was checked |
|---|---|
| [MISSING and NULL](../../best-practices/dql.md#missing-and-null) | The `WHERE` table (11 expressions), and the related behavior: MISSING in projections, comparisons between different types, the position of `null` and missing values in `ORDER BY`, and aggregates over zero documents |
| [Indexing soft-delete filters](../../best-practices/deletion-and-storage.md#indexing-soft-delete-filters) | The four plans |
| [ON ID CONFLICT](../../best-practices/dql.md#on-id-conflict) | The four policies; that an `INSERT` of several documents is atomic; the syntax errors of [INITIAL DOCUMENTS](../../best-practices/dql.md#initial-documents) and of [INSERT ... SELECT](../../best-practices/dql.md#insert--select) |
| [UPDATE](../../best-practices/dql.md#update) | The errors for `SET _id`, the same path set twice, an array element, `items[:key]`, clauses in the wrong order, a `COUNTER` declared without `COLLECTION`, and a fractional increment; and that a `SET` to the current value is recorded as a mutation |
| [Local Write Semantics You Must Know](../crdt-types.md#local-write-semantics-you-must-know) | The seven rows. In addition, `UNSET obj` followed by `SET obj = 5` gives `5` |
| [Keep type declarations consistent](../../best-practices/data-modeling.md#keep-type-declarations-consistent) | Three rows: a `REGISTER` object followed by an undeclared nested `SET`, an undeclared number followed by `INCREMENT`, and `PN_INCREMENT` followed by `INCREMENT`. Also an `INSERT` that declares a `COUNTER` |
| [What strict mode changes](../../best-practices/data-modeling.md#what-strict-mode-changes) | The table |
| [Subscription Rules](../../best-practices/sync-and-subscriptions.md#subscription-rules) | The error messages (12 cases), and what `DQL_RESTRICT_SUBSCRIPTIONS = false` allows ([LIMIT and ORDER BY in subscriptions](../../best-practices/sync-and-subscriptions.md#limit-and-order-by-in-subscriptions)) |
| [Default Data with INITIAL Documents](../../best-practices/data-modeling.md#default-data-with-initial-documents) | The table of the behavior on a device |
| [Working with arrays](../../best-practices/data-modeling.md#working-with-arrays) | `:tag IN tags`; `array_contains` does not use an index, while a path inside a map does |

**Used in:** [MISSING and NULL](../../best-practices/dql.md#missing-and-null), [Indexing soft-delete filters](../../best-practices/deletion-and-storage.md#indexing-soft-delete-filters), [ON ID CONFLICT](../../best-practices/dql.md#on-id-conflict), [INITIAL DOCUMENTS](../../best-practices/dql.md#initial-documents), [INSERT ... SELECT](../../best-practices/dql.md#insert--select), [UPDATE](../../best-practices/dql.md#update), [Local Write Semantics You Must Know](../crdt-types.md#local-write-semantics-you-must-know), [Keep type declarations consistent](../../best-practices/data-modeling.md#keep-type-declarations-consistent), [What strict mode changes](../../best-practices/data-modeling.md#what-strict-mode-changes), [Subscription Rules](../../best-practices/sync-and-subscriptions.md#subscription-rules), [LIMIT and ORDER BY in subscriptions](../../best-practices/sync-and-subscriptions.md#limit-and-order-by-in-subscriptions), [Default Data with INITIAL Documents](../../best-practices/data-modeling.md#default-data-with-initial-documents), [Working with arrays](../../best-practices/data-modeling.md#working-with-arrays).

### JOIN, RETURNING, document ID, and timestamp statements of the guide held

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | Checks on one device without sync that ran the statements of the sections linked below and compared the results with them |

The results matched these sections:

- **Joins** ([Joining Collections](../../best-practices/dql.md#joining-collections)):
  - Without an index, a join failed with `Joining to "o" disallowed without appropriate index support` ([Index requirement](../../best-practices/dql.md#index-requirement)). A join on `_id` and a join with `USE INDEX ''` worked without an index.
  - `INNER`, `LEFT` (also with a filter inside `ON`), and `RIGHT` joins, and `WHERE o._id IS MISSING`, returned the rows in [Join types](../../best-practices/dql.md#join-types).
  - `SELECT *` returned one nested object per alias, `c.*, o.total` a flat row, and `SELECT _id` a composite ID; a field `name` present on both sides failed with `Ambiguous reference to field` ([Result shape](../../best-practices/dql.md#result-shape)).
  - `FULL OUTER`, `CROSS`, and comma joins, and joins in `UPDATE`, were rejected, and a `RIGHT JOIN` after the first join failed with `RIGHT OUTER join that isn't the first join is not supported` ([Restrictions](../../best-practices/dql.md#restrictions)).
  - An observer of a join was called when either collection changed ([Joins in observers](../../best-practices/dql.md#joins-in-observers)). Whether its rows include `_id` is described in [Observer rows include _id only when it is projected, except with Flutter's registerObserver](observer-behavior.md#observer-rows-include-_id-only-when-it-is-projected-except-with-flutters-registerobserver).
- **`RETURNING`** ([RETURNING](../../best-practices/dql.md#returning)): documents skipped by `DO NOTHING` and documents that `DO UPDATE_LOCAL_DIFF` left unchanged were not returned. `UPDATE` returned the documents after the update, and `DELETE` the documents before they were deleted. `EVICT ... RETURNING COUNT(*)` returned the number of documents. `mutatedDocumentIDs` and `commitID` were populated as well.
- **Document IDs** ([Allowed values](../../best-practices/data-modeling.md#allowed-values)): strings, objects, integers, booleans, and arrays were accepted; a float failed with `Floats are not supported in document IDs`, and `null` with `Null document ID not allowed`. Two composite IDs whose keys differ only in order identify the same document: inserting the second failed with `Identifier conflict`, and a lookup with the keys in the other order found the document. Without `_id`, Ditto generated a string ID. More ID comparisons are in [Document IDs compare by type and exact value](#document-ids-compare-by-type-and-exact-value).
- **Timestamps** ([Store UTC with a zone designator](../../best-practices/data-modeling.md#store-utc-with-a-zone-designator)): `'2026-10-08T10:30:45Z' < '2026-10-08T10:30:45.123Z'` is `false`. `ORDER BY` on strings with a mixed number of fractional digits is not chronological: three documents with `'2026-10-08T10:30:45Z'`, `'2026-10-08T10:30:45.000500Z'`, and `'2026-10-08T10:30:45.123Z'` (in chronological order) came back as `...45.000500Z`, `...45.123Z`, `...45Z`. `date_part` of a string without a time zone is MISSING.

**Used in:** [Joining Collections](../../best-practices/dql.md#joining-collections), [RETURNING](../../best-practices/dql.md#returning), [Allowed values](../../best-practices/data-modeling.md#allowed-values), [Store UTC with a zone designator](../../best-practices/data-modeling.md#store-utc-with-a-zone-designator).

### The function rules of DQL Functions and Operators held

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. 184 expressions, each evaluated with `SELECT <expression> AS v FROM system:dual`: 171 compared with a rule that [DQL Functions and Operators](../dql-functions.md) states in its text, and 13 only recorded. Five more checks wrote documents to a collection. The page's `expression` → `result` examples are checked separately, as [Checks of the Guide Itself](how-we-tested.md#checks-of-the-guide-itself) describes |
| Documentation | The [DQL operators and expressions](https://docs.ditto.live/dql/operator-expressions) reference says that `object_set` on an existing key without `replace-existing`, and `object_unset` and `object_rename` of a key that does not exist, raise an error, and that `decode` matches when type and value match |

All 176 checks gave the result that the page states:

- **MISSING instead of an error**: `concat('a', 1)`, `'a' || 1`, `lower(1)`, `date_add` on a string without a time zone, and `date_add` with its arguments swapped. In a projection, the alias was absent from the row; in `WHERE`, the row was excluded, also under `NOT`.
- **Dates**: `date_add`, `date_sub`, `date_trunc`, and `date_range` returned strings for string input and integers for numeric input. `date_cast` of a string without a time zone gave MISSING, and an integer when a format was passed. Every part name on the page was accepted; `week`, `quarter`, `dow`, and `doy` gave MISSING in `date_part` and `date_trunc`, and `weekday` in `date_add`. Comparing an ISO string with `clock()` gave MISSING.
- **`tz_offset` with `'TZN'`** returned the offset in force on 1970-01-01, neither the current nor the standard-time offset: `Europe/London` gave `60` (the United Kingdom kept UTC+1 all year in 1970), `Asia/Singapore` `450` (UTC+7:30 until 1982), and `Pacific/Apia` `-660` (UTC-11 until 2011).
- **Conditional functions**: `coalesce` and `ifmissingornull` skipped both `null` and missing values, and `nvl` replaced both. `ifmissing(null, 0)` was `null`, and `ifnull` returned MISSING when it reached a missing value. `decode` did not match the string `'2'` with the number `2`, matched the float `2.0` with the integer `2`, returned `null` without a default, and returned MISSING for a missing input. `CASE` without `ELSE` gave `null`.
- **Types**: `type()` returned each of its nine names and never `'number'`. `json_type()` returned `'number'` for integers and floats and `'null'` for a missing value. `is_number()` returned `null` for `null` and MISSING for a missing value. Integer division stayed an integer, a `cast` that could not convert gave MISSING, and `ceil` and `floor` of a float returned floats.
- **Strings**: `LIKE` was case-sensitive and `ILIKE` was not. In `SIMILAR TO`, `.` matched only a dot, the pattern had to match the whole string, and `|`, `[...]`, `*`, `+`, `?`, and `{n}` worked. `ESCAPE '!'` and `ESCAPE '\\'` escaped `%`, and `starts_with` treated `%` literally. `pos` returned `-1` when the substring was not found.
- **Objects**: `object_set` on an existing key without `true`, and `object_unset` and `object_rename` of a key that did not exist, gave MISSING without an error. `object_rename` onto an existing key overwrote it. `{} IS NULL` was `false`.
- **Arrays and transformations**: `x NOT IN [...]` did not match a document without `x`, and `5 BETWEEN 10 AND 1` was `false`. Over an empty array, `EVERY` was `true` and `ANY AND EVERY` `false`. `ANY ... IN` looked only at the direct values of an object, and `WITHIN` also at nested ones. `ARRAY ... FOR` skipped MISSING values; in `OBJECT ... FOR`, the later of two equal names won; a missing source gave MISSING, and a number `null`.
- **Other**: `duration_cast` worked with the units `'seconds'` and `'ms'`, and `duration_format` with `'ms'`, as the reference lists them. `deserialize_json` worked in `INSERT`, `request_info()` returned `app_id`, `request_id`, and `start_time`, and `system:dual` held one document.

The values that were only recorded: an element of `OBJECT ... FOR` whose name is not a string was left out; `joinstr` also accepted separate values (`joinstr(', ', 'a', 'b')` is `'a, b'`); `ceil` of an integer returned an integer; `ARRAY ... FOR` over an object returned its values; `duration_cast` and `duration_format` gave MISSING with the unit `'s'`.

**Not tested:** what the page says about indexes; functions that the page does not describe, such as `object_content`; date and duration formats and time zones other than those above; arguments from Dart (the arguments came from JavaScript).

**Used in:** [Checks of the Guide Itself](how-we-tested.md#checks-of-the-guide-itself), [DQL Functions and Operators](../dql-functions.md#dql-functions-and-operators).

### ADVISE returned the documented output

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. `ADVISE` for the two example statements of [ADVISE](../../best-practices/indexing-and-performance.md#advise) and for an ID lookup |

- `ADVISE` returned the same JSON as the two example outputs in [ADVISE](../../best-practices/indexing-and-performance.md#advise).
- For an ID lookup, the result was `outcome: "no advice available for statement"`.

**Used in:** [ADVISE](../../best-practices/indexing-and-performance.md#advise).

## Writes and Query Arguments

### Statements without WHERE change every document

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. `UPDATE`, `DELETE`, and `EVICT` without `WHERE` on a collection; `SET a.b = 1` on documents in which `a` held a string, an array, `null`, a number, or an object |

- `UPDATE items SET n = 1`, `DELETE FROM items`, and `EVICT FROM items` without `WHERE` were accepted and changed every document in the collection. Nothing asked for confirmation or logged a warning.
- `SET a.b = 1` replaced `a` with `{"b": 1}` when `a` was a string, an array, `null`, or a number, without an error, and the old value was lost. When `a` was an object, `b` was added to it.

**Used in:** [UPDATE](../../best-practices/dql.md#update), [DELETE and EVICT](../../best-practices/dql.md#delete-and-evict).

### Wrong argument types fail silently

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. Statements with `:name` placeholders, run with arguments that are missing, unused, misnamed, or of the wrong shape |

| Mistake | Result |
|---|---|
| A placeholder without an argument | `Parameter id was not provided` |
| An argument that the statement does not use | No effect |
| An argument name with the colon (`{':id': 'a'}`) | Fails as if the argument were missing |
| `$id` instead of `:id` | Syntax error |
| `IN :ids` with a single string instead of an array | No error, no rows |
| `= :ids` with an array | No rows |
| `IN :ids` with an empty array | No error, no rows |

- Both cases of the wrong shape (a single value for `IN`, an array for `=`) are easy to miss, because nothing reports them.
- `=` between an array field and an array argument compares the elements.

**Used in:** [Always pass values as parameters](../../best-practices/dql.md#always-pass-values-as-parameters), [Filtering by Membership](../../best-practices/dql.md#filtering-by-membership).

### User input embedded in a statement changes what it matches

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync, a collection of three documents. The user input `nobody' OR '1'='1` embedded as a string literal in a `SELECT` and in a `DELETE`, and the same value passed as an argument |

- With the input embedded as a string literal, the `SELECT` returned all three documents, and the `DELETE` built the same way deleted all three.
- Passed as an argument, the same value matched no document.

**Used in:** [Input Validation and Query Parameters](../../best-practices/security.md#input-validation-and-query-parameters).

### DELETE and EVICT with USE IDS remove the listed documents

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. `DELETE FROM orders USE IDS 'a'`, `DELETE FROM orders USE IDS 'b' WHERE true`, and `EVICT FROM orders USE IDS 'c'`, each followed by reading `mutatedDocumentIDs()`. Separately, `DELETE FROM orders USE IDS LIST :ids` and `EVICT FROM orders USE IDS LIST ['c']`, and `DELETE FROM orders USE IDS 'a' WHERE status = 'open'`, `EVICT FROM orders USE IDS 'b' WHERE total > 0`, and `DELETE FROM orders USE IDS 'c' WHERE status = 'paid'`, whose condition `c` does not match |

- Each statement removed its documents and listed them in `mutatedDocumentIDs()`; documents that were not listed remained.
- With a `WHERE` clause, only the listed documents that also matched the condition were removed: `a` and `b` were, and `c` remained.

**Used in:** [USE IDS](../../best-practices/dql.md#use-ids), [DELETE and EVICT](../../best-practices/dql.md#delete-and-evict).

## Comparisons, Sort Order, and Paging

### Comparisons across types are MISSING, and strings sort by code point

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. Expressions evaluated in queries, and `ORDER BY` on a field that held values of several types |

| Expression | Result |
|---|---|
| `5 / 2` | `2` |
| `1 / 0`, `1 % 0` | MISSING, without an error |
| `1 = '1'` | MISSING, not `false` |
| `'a' \|\| null` | `null` |
| `'a' \|\| missing` | MISSING |
| `'B' < 'a'`, `'é' > 'z'`, `'10' < '9'` | `true`: strings compare by Unicode code point |

- `LIKE` is case-sensitive.
- `ORDER BY ... ASC` on a field with mixed types returned `false`, `true`, numbers (`2`, `10`), strings (`'10'`, `'B'`, `'b'`), arrays, objects, `null`, and missing values, in that order.

**Used in:** [Literals](../../best-practices/dql.md#literals), [MISSING and NULL](../../best-practices/dql.md#missing-and-null), [ORDER BY](../../best-practices/dql.md#order-by), [String Functions](../dql-functions.md#string-functions), [Arithmetic, Conversion, and Other Functions](../dql-functions.md#arithmetic-conversion-and-other-functions).

### Descending order puts missing and null first

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. Four documents whose field `v` was `2`, `1`, `null`, and missing |

| Order | Result |
|---|---|
| `ORDER BY v ASC` | `1`, `2`, `null`, missing |
| `ORDER BY v DESC` | missing, `null`, `2`, `1` |

`DESC` reverses the whole sequence, including `null` and missing values. A newest-first list (`ORDER BY createdAt DESC`) therefore shows documents without `createdAt` at the top.

**Used in:** [ORDER BY](../../best-practices/dql.md#order-by), [MISSING and NULL](../../best-practices/dql.md#missing-and-null).

### Rows with equal sort keys come back in _id order

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | Two devices. The writing device inserted 40 documents with `priority: 1` (`_id` `t00` to `t39`) one at a time, in an order different from their `_id` order, and the other device received them. On both devices, we compared `SELECT _id FROM tasks ORDER BY priority` (with `LIMIT 10`, with `DESC LIMIT 10`, and without a limit) and the order without `ORDER BY`: first as received, then after other fields of the first three rows had been updated on the writing device and on the receiving device, and then after an index on `priority` had been created. The same with 3,000 documents, inserted 100 at a time. An observer of `ORDER BY priority LIMIT 10` on the receiving device showed whether an update of a document outside its result called it |

- Rows with the same sort key came back in ascending `_id` order, and `LIMIT 10` returned the first 10 rows of the full result. The results were the same with 40 and with 3,000 documents.
- With `DESC`, the ties stayed in ascending `_id` order, so `DESC` does not return the reverse of `ORDER BY priority`.
- Without `ORDER BY`, the rows also came back in ascending `_id` order. The insertion order is not followed.
- The order was the same on the writing and on the receiving device, and it did not change after the first rows were updated on either device or after the index was created. The observer was not called for updates of documents outside its result (as described in [When an observer fires depends on its query](observer-behavior.md#when-an-observer-fires-depends-on-its-query)).
- This order is not documented; in these tests, it never varied.

**Not tested:** more than one collection; `_id` values other than strings, including composite IDs; more than one tied value; `JOIN`; sorting after `GROUP BY`; an index on only one of the two devices.

**Used in:** [ORDER BY](../../best-practices/dql.md#order-by).

### OFFSET pages repeat rows after inserts, and keyset pages do not

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. Pages of four documents read with `LIMIT :limit OFFSET :offset` and with keyset pagination, with one document inserted at the top after the first page had been read |

- `LIMIT :limit OFFSET :offset` accepted parameters. After the insert, the second `OFFSET` page repeated the last row of the first page.
- Keyset pagination with `_id` as the tie-breaker (`WHERE createdAt < :at OR (createdAt = :at AND _id < :id)`) returned no duplicates and skipped nothing.

**Used in:** [LIMIT and OFFSET](../../best-practices/dql.md#limit-and-offset).

## Numbers and Strings in DQL

### Integers and floats form one group, but SELECT DISTINCT returns both

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. One field held three values: the DQL literal `1` (`type()` returns `integer`), the DQL literal `1.0` (`float`), and `1.0` passed from JavaScript, where it is the integer 1 (`integer`). Equality filters, `GROUP BY`, `SELECT DISTINCT`, and `COUNT(DISTINCT ...)` on the field |
| Documentation | The 5.3.0 release notes say that numerically equal integers and floats, such as `1` and `1.0`, form the same `GROUP BY` group and count once in `DISTINCT` aggregates, including inside arrays and objects (QE-1230) |

- `WHERE n = 1`, `WHERE n = 1.0`, and `WHERE n = :n` (with the JavaScript value 1) each returned all three documents. After an index on `n` was created, `WHERE n = 1` returned the same; it was the only form checked with the index.
- `GROUP BY n` returned one group with all three documents (`c: 3`), and `COUNT(DISTINCT n)` was 1. Up to SDK 5.2, the two types formed two groups, and the count was 2.
- `SELECT DISTINCT n` still returned two rows, `{n: 1}` and `{n: 1}`: the change covers `GROUP BY` and the `DISTINCT` aggregates, not `SELECT DISTINCT`. `GROUP BY cast(n AS float)` also gave one group.
- Arithmetic with a float gives a float: `UPDATE ... SET n = qty * 2.5`, with `qty` at 4, stored `n` as the float `10`. A float is rejected as a document ID even when it is `2.0`: `Floats are not supported in document IDs` (see [Document IDs compare by type and exact value](#document-ids-compare-by-type-and-exact-value)).
- Dart has separate `int` and `double` types, and values such as `jsonDecode('10.0')` and `price * 1.0` are doubles, so a Flutter app can probably store both types in one field in the same way.

**Not tested:** numbers inside arrays and objects.

**Used in:** [Type Checking](../dql-functions.md#type-checking), [Changes in SDK 5.3](../upgrading.md#changes-in-sdk-53), [Arguments and value types in JavaScript](../../best-practices/platforms/javascript.md#arguments-and-value-types-in-javascript).

### Unrecognized backslash escapes lose the backslash without an error

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. String literals evaluated with `SELECT ... FROM system:dual` |
| Documentation | The 5.3.0 release notes say that single-quoted strings accept doubled apostrophes (QE-1207), and that unrecognized backslash escapes, `\'` inside double-quoted strings, and unescaped control characters inside double-quoted strings are deprecated and will become errors in a future release |

- `'O''Reilly'` and `'O\'Reilly'` both returned `O'Reilly`.
- `'a\qb'` returned `aqb`: DQL drops the backslash of an escape that it does not know, without an error or a warning. A regular expression or a Windows path in a literal loses its backslashes this way.
- `"it\'s"`, a deprecated form, returned `it's`.

**Not tested:** control characters inside double-quoted strings.

**Used in:** [Changes in SDK 5.3](../upgrading.md#changes-in-sdk-53), [Literals](../../best-practices/dql.md#literals).

### char_length counts code points, and JavaScript damages lone surrogates

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. String functions on strings with emoji, combining characters, NUL, and the byte order mark; strings with unpaired UTF-16 surrogates written from JavaScript as field values, as document IDs, and as query arguments |

- `char_length` counts Unicode code points: `'👍'` gives `1` (its JavaScript `length` is 2), a family emoji of five code points joined with zero-width joiners gives `5` (JavaScript: 8), and `'café'` in NFD (with a combining accent) gives `5`. This is neither the number of characters a user sees nor the number of UTF-16 code units. `substr` also counts code points.
- Case conversion can change the length: `upper('straße')` is `'STRASSE'`, and `lower('İstanbul')` is `'i̇stanbul'` (`i` followed by a combining dot).
- NUL (`\u0000`) and the byte order mark (U+FEFF) are stored unchanged.
- An unpaired surrogate is not replaced with U+FFFD, as Node.js's `Buffer.from(s, 'utf8')` does. Instead, it is combined with the next code unit into another character, and the next character disappears. None of these writes raised an error:

| String written from JavaScript | Stored as |
|---|---|
| `'hello👍'.slice(0, 6)` (the emoji cut in half) | `'hello🐀'` (U+1F400) |
| `'a\ud800b'` | `'a'` followed by U+10062; the `b` is lost |
| `'\udc4d'` (an unpaired low surrogate) | U+23400 |

- Document IDs change in the same way. Query arguments change in the same way too, so a lookup with the same string on the same device finds the document, but the `_id` it returns differs from the original string.

**Not tested:** what devices on other platforms receive (probably the changed characters); the Flutter SDK (Dart strings are UTF-16 as well and can hold the same unpaired surrogates).

**Used in:** [String Functions](../dql-functions.md#string-functions), [Arguments and value types in JavaScript](../../best-practices/platforms/javascript.md#arguments-and-value-types-in-javascript).

### Date functions read only the ISO 8601 and epoch-millisecond forms of a JavaScript date

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync, the JavaScript SDK on Node.js 24 in the time zone Asia/Tokyo. One instant, `2026-11-06T13:30:00.123Z`, written in each form below as a field value through an argument; then `type()`, `date_part(at, 'year')`, and `date_cast(at)` of the field. `Date()` without `new` took the time of the run |

| Form | Stored value (`type()`) | `date_part(at, 'year')` | `date_cast(at)` |
|---|---|---|---|
| `toISOString()` | `'2026-11-06T13:30:00.123Z'` (`string`) | `2026` | `1793971800123` |
| `getTime()` (epoch milliseconds) | `1793971800123` (`integer`) | `2026` | `1793971800123` |
| `toString()` | `'Fri Nov 06 2026 22:30:00 GMT+0900 (Japan Standard Time)'` (`string`) | MISSING | MISSING |
| `toLocaleString()` (the same string as `toLocaleString('en-US')`) | `'11/6/2026, 10:30:00 PM'` (`string`) | MISSING | MISSING |
| `toUTCString()` | `'Fri, 06 Nov 2026 13:30:00 GMT'` (`string`) | MISSING | MISSING |
| `toDateString()` | `'Fri Nov 06 2026'` (`string`) | MISSING | MISSING |
| `Date()` without `new` | A string in the form of `toString()` (`string`) | MISSING | MISSING |

- `toString()` and `toUTCString()` name a zone (`GMT+0900`, `GMT`) and were still MISSING: the string must be ISO 8601, and a zone designator alone is not enough.
- No write and no query raised an error. A `Date` object passed as the argument is stored as an empty object `{}` (see [JavaScript values that are not plain JSON change when stored](javascript-sdk.md#javascript-values-that-are-not-plain-json-change-when-stored)), and both functions return MISSING for it as well.

**Not tested:** ISO 8601 strings with an offset such as `+09:00` and strings with a date only; `date_cast` with an explicit format; other locales and time zones; the same strings written from the other SDKs, which reach DQL as the same strings.

**Used in:** [IDs and Timestamps in JavaScript](../../best-practices/platforms/javascript.md#ids-and-timestamps-in-javascript).

## Document IDs and Field Names

### Document IDs compare by type and exact value

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync: 15 kinds of `_id` inserted with `ON ID CONFLICT DO NOTHING`, then looked up with `WHERE _id = ...`, and string IDs of increasing length. Two offline devices that each created a document with a composite ID, then synced |

| IDs | Result |
|---|---|
| `1` and `'1'` | Two documents |
| `true` and `'true'` | Two documents |
| `'A'` and `'a'` | Two documents |
| `'1'` and `' 1'` | Two documents |
| `'é'` as one code point (U+00E9) and as `e` followed by a combining accent (U+0065 U+0301) | Two documents: Unicode forms are not normalized |
| `''` (the empty string) | Accepted |
| `0` | Accepted |
| `-0` | Rejected with `Invalid document id`, as a float |
| A `BigInt` of 2^60 | Accepted |

- `WHERE _id = 1` returned only the document with the number, and `WHERE _id = '1'` only the one with the string.
- **Length**: a string ID can have up to 254 bytes in UTF-8 (254 ASCII characters, or 84 characters of 3 bytes each). From 255 bytes, the write fails with `Serialized document ID is too large. Limit is 256 bytes`: the limit of 256 bytes applies to the serialized form. IDs built from user input or e-mail addresses need a length check.
- **Across devices**: two offline devices created a document each, with IDs that differed as follows, and then synced:

| The two IDs differ in | After sync |
|---|---|
| The order of the keys only, also of nested keys | One document with the fields of both |
| The type of one value only (`n: 1` and `n: "1"`) | Two documents |
| The order of an array only (`["x", "y"]` and `["y", "x"]`) | Two documents |

- The `_id` of the merged document comes back with its keys in name order (`{"orderId": "o1", "storeId": "s1"}`). When each device builds an ID by a fixed rule, such as a composite of a store and a date, every device must produce the same value types and the same array order.

**Used in:** [Allowed values](../../best-practices/data-modeling.md#allowed-values).

### Field names can contain dots and backticks, or be empty

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. Documents passed as arguments with field names that contain special characters, then read and written with `SELECT`, `SET`, and `UNSET` |

- Field names in a document passed as an argument are stored unchanged, including `a.b`, `with space`, `item-1`, `$x`, `0`, the empty string, and `` tick`name ``. Quoted with backticks, each of them can be read and written.
- A backtick inside a name is written twice (`` `tick``name` ``). A single backtick is a syntax error. This is the same in `SELECT`, `SET`, and `UNSET`.
- A quoted `` `a.b` `` is one field whose name contains a dot, different from the unquoted `a.b`, which is the field `b` inside `a`. Both can exist in the same document, and each can be read and written on its own. A map key that contains a dot works the same way: `` items.`x.y`.q `` treats `x.y` as one key.
- `é` in NFC and `é` in NFD are two different field names, as with document IDs (see [Document IDs compare by type and exact value](#document-ids-compare-by-type-and-exact-value)).

**Used in:** [Adding, updating, and removing map entries](../../best-practices/data-modeling.md#adding-updating-and-removing-map-entries), [Field names](../../best-practices/data-modeling.md#field-names).

### Names are case-sensitive, and most DQL keywords are accepted as bare names

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. Collection and field names that differ only in case, and 32 DQL keywords used as bare collection names and field names |
| Documentation | Ditto's DQL identifiers reference says that an identifier equal to a reserved keyword must be quoted. It lists `ORDER`, `SELECT`, `FROM`, `WHERE`, `VALUE`, `ALL`, and `COLLECTION` as reserved, `COUNT` among the keywords that are no longer reserved since 5.0, and `KEY` in neither list |

- Collection names and field names are case-sensitive: `Orders` and `orders` are different collections.
- Of the 32 keywords used as bare names, only `collection` as a collection name was a syntax error. `order`, `select`, `from`, `where`, `value`, `key`, `count`, and `all` (as a collection name), among others, were accepted.
- `null`, `true`, and `missing` are probably read as literals rather than as fields, which changes the meaning of a statement without an error.

**Not tested:** whether the statements with keyword names returned the intended results; the test checked only whether they were syntax errors.

**Used in:** [Reserved words](../../best-practices/dql.md#reserved-words), [Field names](../../best-practices/data-modeling.md#field-names).

## Indexes and Query Plans

### EXPLAIN runs no statement, and PROFILE runs it

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. `EXPLAIN` and `PROFILE` with each kind of statement |

- **`EXPLAIN`** accepted `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `EVICT`, `CREATE INDEX`, `DROP INDEX`, and `ADVISE`, and executed none of them. `SHOW` and `ALTER SYSTEM` were rejected with `Explain DML is not supported`, a message that does not match the kind of statement.
- **`PROFILE`**: `PROFILE SELECT` returned the two result rows followed by one row with `~request_profile`. `PROFILE UPDATE` executed the update and returned one row, the profile. `PROFILE SHOW` did not fail and returned only the result of `SHOW`, without a profile row.

**Used in:** [EXPLAIN and PROFILE](../../best-practices/indexing-and-performance.md#explain-and-profile).

### The conditions of the Index Usage Rules table produced the plans it lists

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same plans |
| Setup | One device without sync, 50,000 documents, with one single-field index on each of the fields. `COUNT(*)` with each condition; `EXPLAIN` for the plan, and the median time, with other tests running on the same Mac |

| Condition | Plan | Time |
|---|---|---|
| `status = 'open'` (5,000 matches) | Index scan | 7 to 11 ms |
| `status IN ['open', 'paid']` | Index scan | 14 to 31 ms |
| The same condition written with `OR` | Index scan | 19 to 22 ms |
| `OR` of two fields | Union scan | 20 to 35 ms |
| `AND` of two fields | Intersect scan | 7 to 8 ms |
| `LIKE 'name-001%'`, and a range | Index scan over a range | 2 to 4 ms |
| `note IS MISSING` (500 matches) | Index scan | 2 ms |
| `status != 'open'`, and `NOT status = 'open'` (45,000 matches) | Index scan | 64 to 124 ms |
| `LIKE '%001%'`, and `lower(status) = 'open'` | Collection scan | 61 to 91 ms |
| `array_contains(tags, 't5')`, and `'t5' IN tags` | Collection scan | 70 to 150 ms |

- When a condition matches most documents, an index scan is no faster than a collection scan: `status != 'open'` took as long through the index as the scans did.

**Not tested:** the other conditions of the table; composite indexes, which [Index plans returned the right rows in the right order](#index-plans-returned-the-right-rows-in-the-right-order) covers.

**Used in:** [Index Usage Rules](../../best-practices/indexing-and-performance.md#index-usage-rules).

### With strict mode on, the planner does not use secondary indexes

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result. Strict mode turned on and then reset, in Swift on macOS and Kotlin on the Android 16 emulator: one run each |
| Setup | One device without sync, three documents in `orders` and an index on `status`. (1) In one store, `ALTER SYSTEM SET DQL_STRICT_MODE = true` before the documents and the index were written, and in another store the default; then `EXPLAIN SELECT * FROM orders WHERE status = 'open'` in each. (2) In a third store, the index was created first; then we turned strict mode on and off again with `ALTER SYSTEM` and, in each state, ran `EXPLAIN` for the query on `status`, for `WHERE _id = 'a'`, and for `SELECT COUNT(*) FROM orders`, and `ADVISE SELECT * FROM orders WHERE total > 15` |

| Plan or result | Strict mode off | Strict mode on |
|---|---|---|
| Query on the indexed field, index created while strict mode was on | — | `scan` and `filter`; in the store with the default, `indexScan` |
| Query on the indexed field, index created before strict mode was turned on | `indexScan` and `fetch`, before and after strict mode | `scan` and `filter` |
| `WHERE _id = 'a'` | `idScan` | `idScan` |
| `SELECT COUNT(*) FROM orders` | `countScan` | `countScan` |
| `ADVISE SELECT * FROM orders WHERE total > 15` | Suggests ``CREATE INDEX IF NOT EXISTS adv_orders_total ON default:`orders` (`total` ASC)`` | `no advice available for statement` |

- `EXPLAIN` shows these operators below the `authorise` and `sequence` operators that every plan starts with.
- The query on `status` returned the same document in both modes; only the plan changed.
- The index was used again as soon as strict mode was turned off; it did not have to be created again. `ALTER SYSTEM RESET DQL_STRICT_MODE` turned it off as well, and JavaScript, Swift, and Kotlin showed the same plans (see [Setting the request history qualifiers merges them, and RESET restores the defaults](configuration-and-diagnostics.md#setting-the-request-history-qualifiers-merges-them-and-reset-restores-the-defaults)).

**Not tested:** the time on a large collection; composite indexes; strict mode set at startup with `DittoConfig.systemParameters` or an environment variable instead of `ALTER SYSTEM`.

**Used in:** [What strict mode changes](../../best-practices/data-modeling.md#what-strict-mode-changes), [Strict mode and data types](../../best-practices/indexing-and-performance.md#strict-mode-and-data-types), [System Parameters Reference](../system-reference.md#system-parameters-reference).

### Mixed type declarations change what a query reads, not the index results

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. Documents in which `price` was written as a `REGISTER`, as a `MAP`, first as a `REGISTER` and then as a `MAP`, and in the reverse order. With and without an index on `price.amount` (created before or after the writes), we compared `WHERE price.amount > 10 ORDER BY price.amount` without a declaration, with `COLLECTION t (price REGISTER)`, and with `COLLECTION t (price MAP)`. In a second case, two offline devices rewrote 20 documents, one with `MAP` and the other with `REGISTER` |
| Documentation | Ditto's [Indexing](https://docs.ditto.live/dql/indexing) documentation says that only the most recently written data-type variant of a field is indexed, so results can be incorrect or mis-ordered when a field has several variants and an index on it serves part of a query |

- With and without the index, the rows and their order were the same, whether the index was created before or after the writes, and also when two devices wrote. The incorrect or mis-ordered results that the documentation describes did not occur with this query.
- `EXPLAIN` showed that only the query without a declaration used the index. The queries that declared `price REGISTER` or `price MAP` did not use it.
- A document written with both declarations holds two values under one key, as in [Keep type declarations consistent](../../best-practices/data-modeling.md#keep-type-declarations-consistent). For a document written first as a `REGISTER` and then as a `MAP`, the reads returned different values:

| Read | Value |
|---|---|
| Without a declaration | `25` (the newer value) |
| `COLLECTION t (price MAP)` | `25` |
| `COLLECTION t (price REGISTER)` | `1` (the earlier value) |

- The same happened with two devices. An app version that declares `REGISTER` when it reads does not see the updates that other devices write with `MAP`, and keeps showing the old value.

**Used in:** [Strict mode and data types](../../best-practices/indexing-and-performance.md#strict-mode-and-data-types), [Keep type declarations consistent](../../best-practices/data-modeling.md#keep-type-declarations-consistent).

### Index plans returned the right rows in the right order

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync, each case in a new store. (1) An index on `(group ASC, rank DESC)` and `SELECT _id FROM items WHERE group >= :low ORDER BY group ASC, rank DESC`. (2) Orders inserted out of order, an index on `(status, createdAt DESC)` or, in a separate store, on `(status, createdAt)`, and `WHERE status = :status ORDER BY createdAt DESC`, with `SELECT *` and with `SELECT _id, createdAt`, with and without `LIMIT 2`. (3) An index on `(customerId, createdAt DESC)` and `WHERE customerId = :c AND createdAt >= :since ORDER BY createdAt DESC`, with and without `LIMIT 2`. (4) An index on `a`, and the conditions `1 < a`, `a > 1`, and `2 >= a` |

- Every query used its index and returned the right rows in the right order, also with `LIMIT 2`.
- With a descending key that matches the `ORDER BY`, the plan was `indexScan`, `filter`, `fetch`, with no `sort` step. With the keys in one direction and `ORDER BY ... DESC`, the plan added a `sort` step before `fetch`.
- With only projected fields that the index holds, the plan was `indexScan`, `filter`, `sort`, `projection`: it did not read the documents.
- `1 < a` and `a > 1` returned the same rows.
- Earlier releases returned wrong results in these cases (see [Issues Fixed Since Earlier Releases](../upgrading.md#issues-fixed-since-earlier-releases)).

**Not tested:** composite indexes with more than two keys; descending keys in the first position.

**Used in:** [Composite indexes and key order](../../best-practices/indexing-and-performance.md#composite-indexes-and-key-order).

### An index broken by the migration to 5.1.0 stays broken on later releases

| | |
|---|---|
| Observed on | SDK 5.3.1, 5.2.0, 5.1.0, and 5.0.3, three runs; every run gave the same result |
| Setup | One persistence directory, created on 5.0.3 with documents and an index on `status` in one collection and an index on a second, empty collection, then opened in turn on 5.1.0, 5.3.1, 5.2.0, 5.3.1, and 5.0.3. We added a composite index `(status, n)` on 5.3.1, and on each release counted the documents, listed the indexes, and inserted a document into the second collection. Separately, a directory of 5.0.3 opened directly on 5.3.1 |

- On 5.1.0, the `INSERT` into the empty collection with an index failed with `no such table: ___idx_coll_...`. It kept failing on 5.3.1 and on 5.2.0 with the same directory. After the return to 5.0.3, it worked.
- The directory that went from 5.0.3 directly to 5.3.1 did not have the problem.
- In every direction, all documents and indexes were kept. On 5.0.3, the composite index `idx_status_n` had become two single-field indexes, `idx_status_n_status` and `idx_status_n_n`.

**Not tested:** dropping and creating the index again on 5.3.1, which repaired it on 5.2.0; going back to v4.

**Used in:** [Upgrading and downgrading](../../best-practices/indexing-and-performance.md#upgrading-and-downgrading), [Issues Fixed Since Earlier Releases](../upgrading.md#issues-fixed-since-earlier-releases), [Rolling Back](../upgrading.md#rolling-back).

## Long Conditions and ANY

### Conditions fail at 48 to 98 levels of nesting

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same limits |
| Setup | One device without sync. Conditions of several shapes at increasing depth; and `OR` and `AND` chains without parentheses, of up to 50,000 terms |

| Shape | Deepest that worked |
|---|---|
| `((a OR b) OR c) ...`, each term in another pair of parentheses | 96 levels |
| `((n = 1))` | 97 levels |
| `(a OR (b OR (c ...)))`, nested to the right | **48 levels** |
| `NOT NOT ... n = 1` | 96 `NOT`s |
| An array literal inside an array literal | 98 levels |

- One level more failed with a parser error (`recursion limit exceeded`, or for the array literal `Unexpected token [`), which does not end the process. Code that builds conditions recursively usually nests to the right, which has the lowest limit.
- Chains without parentheses have no such limit: 50,000 `OR` terms took 0.2 to 1.1 seconds, and 50,000 `AND` terms 0.5 to 1.8 seconds.
- A DQL literal has a similar limit on nesting (see [Nesting depth is limited differently for arguments, literals, and paths](documents-and-limits.md#nesting-depth-is-limited-differently-for-arguments-literals-and-paths)).

**Used in:** [Changes in SDK 5.3](../upgrading.md#changes-in-sdk-53), [Filtering by Membership](../../best-practices/dql.md#filtering-by-membership).

### ANY and EVERY work over parameters, literal arrays, and array fields

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. `ANY ... SATISFIES` and `EVERY ... SATISFIES` in `WHERE`, over a parameter array and over a literal array; and three documents with an array `cars` of objects with `color` and `type`, only one of them with a car that was both blue and an SUV, queried with `WHERE ANY car IN cars SATISFIES car.color = 'blue' AND car.type = 'SUV' END` and with the same expression as a projection. Separately, two devices: a subscription with `WHERE ANY s IN :statuses SATISFIES s = status END`, and the same statement as a local query on the receiving device |

- `ANY` over a parameter array and over a literal array returned the two matching documents, the same as `status IN :statuses`, and `EVERY` returned its one match.
- With the condition on two properties, `ANY` matched the one document, and the projection returned the correct value for each document.
- The subscription synced the two matching documents, and the same statement as a local query returned them.
- On SDK 5.1 and 5.2, `ANY` and `EVERY` over a parameter or literal array returned no rows in a local query (see [Issues Fixed Since Earlier Releases](../upgrading.md#issues-fixed-since-earlier-releases)).

**Used in:** [ANY and EVERY](../dql-functions.md#any-and-every).
