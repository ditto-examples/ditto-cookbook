# Performance Measurements

How long Ditto's statements, queries, and observers took, how many writes a device could make in a second, what many top-level fields or many collections cost, how much memory query results and observers kept, and how much CPU a hub spent as more devices connected. How the tests were run, and what they did not cover, is described in [How We Tested](how-we-tested.md). The times come from one Mac and serve to compare approaches; Ditto's own benchmark on an Android device is quoted in [Counting documents](../../best-practices/indexing-and-performance.md#counting-documents). The rules that follow from these observations are in [Query Scope and Execution](../../best-practices/indexing-and-performance.md#query-scope-and-execution), [Index Usage Rules](../../best-practices/indexing-and-performance.md#index-usage-rules), [Indexing soft-delete filters](../../best-practices/deletion-and-storage.md#indexing-soft-delete-filters), [DQL Fundamentals](../../best-practices/dql.md#dql-fundamentals), [INSERT and Conflict Handling](../../best-practices/dql.md#insert-and-conflict-handling), [Large results](../../best-practices/dql.md#large-results), and [Transport Configuration](../../best-practices/setup-and-lifecycle.md#transport-configuration).

**In brief**

- Each `execute` call has a fixed cost, about 0.1 ms for a query by ID and 0.4 to 0.5 ms for a write, so the number of statements matters more than the number of documents: 2,000 inserts took 781 to 1,035 ms one by one and 22 ms as one statement ([The number of execute calls matters more than the number of documents](#the-number-of-execute-calls-matters-more-than-the-number-of-documents)).
- Awaited one at a time, statements that write one document each topped out at about 1,600 to 2,400 documents a second and cost about 1.6 ms of CPU per document on the writing device; 50 to 100 documents per statement reached 5,000 to 10,000 a second for a fraction of the CPU ([One document per statement tops out at about 2,000 writes a second](#one-document-per-statement-tops-out-at-about-2000-writes-a-second)).
- Evicting 10,000 documents took 29 to 30 ms in one statement and 37 to 43 ms in chunks of 1,000, of which the longest took 4.5 to 7.5 ms ([Evicting in chunks costs little more than one statement](#evicting-in-chunks-costs-little-more-than-one-statement)).
- An `INSERT` of a document with 50,000 top-level fields took about 2.4 seconds; the same fields under one map took 62 to 66 ms ([Fifty thousand top-level fields make an INSERT slow](#fifty-thousand-top-level-fields-make-an-insert-slow)).
- The first write to a new collection slows down in proportion to the number of collections, and a collection cannot be removed ([Each new collection makes the first write to a collection slower](#each-new-collection-makes-the-first-write-to-a-collection-slower)).
- `WHERE _id IN :ids` slows down as the list of IDs grows, and `USE IDS LIST :ids` much less: with 10,000 IDs, a count took about 1.1 seconds against 17 to 18 ms ([Long ID lists are faster with USE IDS LIST than with WHERE _id IN](#long-id-lists-are-faster-with-use-ids-list-than-with-where-_id-in)).
- A full-collection `COUNT(*)` took 0.5 ms on 20,000 documents, indexes made filtered queries about 3 to 15 times faster, and a query answered from the index alone took about two thirds of the time ([A full COUNT(*) is fast, and indexes made selective queries several times faster](#a-full-count-is-fast-and-indexes-made-selective-queries-several-times-faster), [A query answered from the index alone took about two thirds of the time](#a-query-answered-from-the-index-alone-took-about-two-thirds-of-the-time)); an index on a field with only two values made a query slower than no index, and a composite index was the fastest ([An index on a field with two values made a query slower than no index](#an-index-on-a-field-with-two-values-made-a-query-slower-than-no-index)).
- Tombstones and evicted documents do not slow queries. 49,000 flagged documents added about 50 ms to every `COUNT(*)` and filter unless every document had the flag, it was indexed, and the query used `isDeleted = false`; reads by ID were not affected ([Tombstones and evicted documents do not slow queries, but flagged documents do](#tombstones-and-evicted-documents-do-not-slow-queries-but-flagged-documents-do)).
- Query strings built for each value were not slower than constant strings with parameters ([Constant query strings were not faster](#constant-query-strings-were-not-faster)).
- An observer of 5,000 documents was called about 5 to 7 times later after a write than an observer of 50, and opening a large store took no longer than opening an empty one ([An observer of 5,000 documents was called several times later than one of 50](#an-observer-of-5000-documents-was-called-several-times-later-than-one-of-50), [Opening Ditto took the same time with an empty store and 100,000 documents](#opening-ditto-took-the-same-time-with-an-empty-store-and-100000-documents)).
- Large query results raise the process's memory, which does not come back after the results are released ([Large query results keep process memory after they are released](#large-query-results-keep-process-memory-after-they-are-released)).
- An observer that returned 200 documents while other devices kept updating them grew the process's memory by about 13 to 14 KiB on every callback; an observer of one row grew about 10 times less ([An observer of 200 documents grows memory on every callback](#an-observer-of-200-documents-grows-memory-on-every-callback)).
- The CPU that a hub spends on each change grows with the number of connected devices ([Hub CPU per change grows with the number of connected devices](#hub-cpu-per-change-grows-with-the-number-of-connected-devices)).

## Statements and Write Rates

### The number of execute calls matters more than the number of documents

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; each time is the median of three repetitions within a run. Every run gave the same order of the methods |
| Setup | (1) Inserting 2,000 new documents in different ways. (2) Reading 500 of 20,000 documents by ID, as 500 queries with `_id = :id` and as one query with `_id IN :ids` |

Inserting 2,000 documents:

| Method | Time |
|---|---|
| 2,000 `INSERT` statements, each awaited | 781 to 1,035 ms |
| One statement with an array parameter | 22 ms |
| 10 statements of 200 documents each | 25 ms |
| 2,000 `tx.execute` calls in one transaction | 273 to 284 ms |
| 2,000 statements sent at once with `Promise.all` | 704 to 782 ms |

- One statement with an array parameter was 36 to 48 times faster than 2,000 awaited statements. Running the 2,000 statements in one transaction did not close the gap: it was still about 13 times slower than the single statement.
- Reading 500 of 20,000 documents took 60 to 61 ms as 500 queries with `_id = :id` and 6 ms as one query with `_id IN :ids`, about 10 times faster.
- Each `execute` call has a fixed cost: about 0.1 ms for a query by ID (see [Constant query strings were not faster](#constant-query-strings-were-not-faster)) and about 0.4 to 0.5 ms for a write. The number of calls therefore matters more than the number of documents.

**Used in:** [INSERT and Conflict Handling](../../best-practices/dql.md#insert-and-conflict-handling), [Query Scope and Execution](../../best-practices/indexing-and-performance.md#query-scope-and-execution).

### One document per statement tops out at about 2,000 writes a second

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs on a 14-core Mac; no other measurement ran at the same time |
| Setup | A writing and a receiving device in separate processes, connected directly over TCP. The writer wrote new documents `{ _id, seq, at, payload }`, each with a 100-byte random `payload`, at a target rate for 10 seconds, awaiting each statement before the next. The receiver subscribed to all documents, had an index on `seq`, and queried for new documents every 50 ms. The delay is the time from the write until the receiver's query saw the document, so it includes the 50 ms query interval. The eight cases ran one after another with the same two processes and stores |

| Target per second × documents per statement | Documents written per second | Time per statement (median) | CPU, writer / receiver | Delay on the receiver: median / 95th percentile / maximum |
|---|---|---|---|---|
| 100 × 1 | 100 | 0.5 to 0.6 ms | 0.4 to 0.5 / 0.3 to 0.4 cores | 29 / 52 to 53 / 56 to 69 ms |
| 500 × 1 | 499 | 0.4 to 0.5 ms | 0.9 to 1.1 / 0.6 to 0.7 cores | 29 to 31 / 53 to 54 / 57 to 59 ms |
| 1,000 × 1 | 888 to 998 | 0.4 to 0.5 ms | 1.6 to 1.8 / 0.8 to 0.9 cores | 31 to 34 / 54 to 58 / 59 to 188 ms |
| 2,000 × 1 | 1,263 to 1,989 | 0.4 to 0.6 ms | 2.6 to 3.0 / 1.0 to 1.2 cores | 32 to 36 / 56 to 60 / 62 to 188 ms |
| 5,000 × 1 | 1,614 to 2,375 | 0.4 to 0.6 ms | 3.3 to 3.8 / 1.3 to 1.4 cores | 32 to 33 / 56 to 57 / 62 to 67 ms |
| 2,000 × 50 | 1,998 | 0.8 to 1.0 ms | 0.5 to 0.7 / 0.5 to 0.7 cores | 31 to 33 / 55 to 57 / 59 to 61 ms |
| 5,000 × 50 | 4,993 | 1.0 to 1.2 ms | 0.9 to 1.1 / 1.0 to 1.3 cores | 36 to 39 / 61 to 64 / 67 to 72 ms |
| 10,000 × 100 | 9,987 | 1.6 to 1.7 ms | 1.1 / 1.4 cores | 48 to 233 / 76 to 729 / 105 to 930 ms |

- Up to 5,000 documents a second, the delays are almost entirely the query interval: if the real delay is a constant few milliseconds, a query every 50 ms measures a median of about 30 ms and a maximum of about 60 ms.
- With one document per statement, awaiting one statement after another reached at most about 1,600 to 2,400 documents a second, and a higher target did not change that.
- With one document per statement, the writer used about 1.6 ms of CPU per document at the highest rate and the receiver about 0.6 ms. With 50 documents per statement, they used about 0.2 ms each, 8 and 3 times less. Because the receiver's CPU drops as well, the receiver probably has work to do for every commit. The receiver's CPU includes maintaining the `seq` index that its queries used.
- The receiver kept up at every rate. After the writer finished, the receiver held every document within 2 ms in most cases, and within 0.11 seconds in every case. Because the cases ran in the same stores, the receiver already held more than 100,000 documents in the last case (resident memory 367 to 422 MiB), so the effects of the rate and of the store size are not separated.
- At every rate, the receiver received every document, and no document became visible in a different order from the order written (see [Changes written in separate statements arrived in the order written](subscriptions-and-replication.md#changes-written-in-separate-statements-arrived-in-the-order-written)).
- One statement is one commit, so the documents of one statement appear on the receiver together (see [Large transactions and statements arrived all at once](subscriptions-and-replication.md#large-transactions-and-statements-arrived-all-at-once)).

**Not tested:** the rate of writes issued in parallel with `Promise.all` ([Parallel writes are safe, but parallel read-modify-write loses updates](transaction-behavior.md#parallel-writes-are-safe-but-parallel-read-modify-write-loses-updates) checked only that they do not break anything); the effect of the store size apart from the rate.

**Used in:** [Pattern 2: Append-only event documents](../../best-practices/data-modeling.md#pattern-2-append-only-event-documents).

### Evicting in chunks costs little more than one statement

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs |
| Setup | One device without sync, 10,000 documents to evict: with one `EVICT` statement, and in chunks of 1,000 |

- One statement took 29 to 30 ms.
- In chunks of 1,000, it took 11 statements, the longest 4.5 to 7.5 ms, 37 to 43 ms in total.
- The local cost is small either way; chunks keep each statement short.

**Used in:** [Batching evictions](../../best-practices/deletion-and-storage.md#batching-evictions).

## Many Fields and Many Collections

### Fifty thousand top-level fields make an INSERT slow

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs |
| Setup | One document with N top-level fields, passed as an argument to `INSERT`. We compared it with the same fields under one map field and with an array of numbers, and measured a read and an `UPDATE` of one field of the largest document |

| Document | `INSERT` time |
|---|---|
| 1,000 top-level fields | 4 ms |
| 10,000 top-level fields | 114 to 130 ms |
| 50,000 top-level fields | 2.4 to 2.5 s |
| The same 50,000 fields under one map field | 62 to 66 ms |
| An array of 100,000 numbers | 11 to 13 ms |

- The time grows faster than the number of top-level fields.
- `object_size` was about 689 KB for both shapes of the 50,000 fields, and the arguments were of the same size, so the difference lies in how the SDK handles top-level fields.
- With 50,000 top-level fields, a read took about 14 ms, and an `UPDATE` of one field about 18 ms.

**Used in:** none yet.

### Each new collection makes the first write to a collection slower

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs. The layout of the database file: one run on SDK 5.2.0 |
| Setup | A store on a single device. We created collections one by one with a first `INSERT` of one document each, and measured each `INSERT`. For comparison, we wrote to existing collections and inserted 1,000 documents into one collection. We also reopened the store, evicted the documents of half of the collections, read `system:collections`, and measured the database file (`ditto_store/db.sql`). In a second test, the device was connected to another device, which subscribed either to nothing or to everything |

| Measurement | Result |
|---|---|
| First `INSERT` into a new collection, average of the first 100 collections | 2.3 to 2.7 ms |
| First `INSERT` into a new collection, average of the 901st to the 1,000th collection | 25 to 29 ms |
| A write to an existing collection | 0.7 ms |
| 1,000 documents into one collection | 0.4 to 0.5 ms each |
| `ditto_store/db.sql` with 1,000 collections of one document each | 17.3 MB (about 17 KB per collection) |
| `ditto_store/db.sql` with the same 1,000 documents in one collection | 0.3 MB |

- The first `INSERT` into a new collection slowed down roughly in proportion to the number of collections that already existed, while writes to existing collections stayed fast.
- After reopening, the first write to a new collection was just as slow (28 to 29 ms after 1,000 collections).
- Evicting the documents of half of the collections did not make the next new collection faster (33 to 35 ms). `DROP COLLECTION` is a syntax error (`expected INDEX`). `system:collections` returned 1,001 collections before the eviction and 1,101 after it (the 100 collections created in between added): collections without documents remained listed. The list includes `__feature_flags`.
- While connected to another device that subscribed to every new collection, the first write to a new collection was slower: 53 to 57 ms on average for the 501st to the 600th collection, against 15 to 16 ms (28 ms in one run) when the other device subscribed to nothing. The last document reached the other device after 92 to 199 ms.
- What we saw in the database file: Ditto creates one SQLite table per collection (`coll_<the name in hexadecimal>`) with three indexes (the primary key, `s`, and `tombstone`). Four B-trees need at least four pages of 4 KB, which fits the growth of the file. These are internal details of the SDK.
- We think the time grows because SQLite reads the whole schema again after every schema change.

**Not tested:** why the time of each creation grows with the number of collections (the explanation above is not confirmed).

**Used in:** [DQL Fundamentals](../../best-practices/dql.md#dql-fundamentals).

## Queries and Indexes

### Long ID lists are faster with USE IDS LIST than with WHERE _id IN

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs. Writes, subscriptions, and the lists of 100,000 IDs: SDK 5.2.0, one or two runs each |
| Setup | A collection of 20,000 documents, counted with `SELECT COUNT(*)` and each form of ID filter. For writes, `UPDATE`, `EVICT`, and `DELETE` with 10,000 IDs. For subscriptions, a second device received 10,000 of the 20,000 documents |

Time for `COUNT(*)`:

| IDs in the list | `WHERE _id IN :ids` | `USE IDS LIST :ids` | `WHERE _id NOT IN :ids` |
|---|---|---|---|
| 1,000 | 14 to 16 ms | 2 ms | 251 to 254 ms |
| 10,000 | 1.07 to 1.11 s | 17 to 18 ms | 2.06 to 2.11 s |
| 30,000 | 5.6 to 5.7 s | 40 ms | 5.7 to 5.8 s |

- With 100,000 IDs on SDK 5.2.0, `IN` took 13.5 seconds and `USE IDS LIST` about 0.08 seconds.
- In `EXPLAIN`, `IN :ids` is an `idScan` (a lookup by ID) followed by a `filter` that checks `_id IN [...]` again. Each document found is probably checked against the whole list again, which is why a longer list is slower. `USE IDS LIST` has no `filter`.
- Writes behaved the same (SDK 5.2.0, 10,000 IDs, 20,000 documents): `UPDATE`, `EVICT`, and `DELETE` with `WHERE _id IN :ids` took 693 to 732 ms, and with `USE IDS LIST :ids` 20 to 65 ms.
- A subscription by an ID list also makes the initial sync slower (SDK 5.2.0). A subscription with `WHERE _id IN :ids` and 10,000 IDs took 3.32 to 3.38 s, and one with `WHERE grp = 'a'`, which selects the same documents, took 0.85 to 0.86 s (with 1,000 IDs: 0.64 s and 0.38 s). After the initial sync, an update of one document arrived in about 31 ms with either subscription. For the initial sync, subscribing by a field that identifies the device or the store is therefore faster than subscribing by a list of document IDs.
- `USE IDS :ids` with an array treats the whole array as one ID. With a small array, it silently returns 0 documents; above 256 bytes, it fails with `SerializedFormOverLimit { limit: 256, ... }`.

**Used in:** [USE IDS](../../best-practices/dql.md#use-ids), [DELETE and Tombstones](../../best-practices/deletion-and-storage.md#delete-and-tombstones).

### A full COUNT(*) is fast, and indexes made selective queries several times faster

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs |
| Setup | One device without sync, 20,000 documents. Counts and filtered queries with and without an index on `(status, createdAt)` |

| Query | No index | With an index on `(status, createdAt)` |
|---|---|---|
| `COUNT(*)` of the whole collection | 0.5 ms | 0.5 ms |
| `SELECT _id` of every document | 63 to 65 ms | 63 to 75 ms |
| `COUNT(*)` with `status = 'paid'` | 25 to 26 ms | 5.4 to 5.6 ms |
| A condition that matches 1% of the documents | 21 to 22 ms | 1.4 to 1.6 ms |
| `ORDER BY createdAt DESC LIMIT 50` | 22 to 25 ms | 7.0 to 8.7 ms |

- A full-collection `COUNT(*)` is cheap, as expected from a count scan that does not read documents: 0.5 ms against more than 60 ms for reading every `_id`. The index did not change it.
- The index made the filtered queries about 3 to 15 times faster: the count with `status = 'paid'` about 4.6 times, the condition that matches 1% about 14 times, and `ORDER BY ... LIMIT 50` about 3 times.

**Used in:** [Counting documents](../../best-practices/indexing-and-performance.md#counting-documents), [Index Usage Rules](../../best-practices/indexing-and-performance.md#index-usage-rules).

### A query answered from the index alone took about two thirds of the time

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; each time is the median of five queries |
| Setup | One device without sync, 50,000 documents of about 1 KB, 5,000 of them matching `status = 'open'`, and an index on `status`. Three projections of the same query |

| Projection | Time |
|---|---|
| `SELECT _id, status` (`EXPLAIN`: `covering: true`, no fetch) | 17 to 19 ms |
| `SELECT _id, status, total` (one field outside the index) | 28 to 29 ms |
| `SELECT *` | 24 to 25 ms |

- The query answered from the index took about two thirds to three quarters of the time of the others in every run.
- Once documents had to be fetched, projecting fewer fields did not make the query faster: of the two benefits of a narrow projection, the one that counts is skipping the fetch.
- The `indexScan` of `SELECT *` was also marked `covering: true` and was followed by a `fetch`. Whether a query is answered from the index alone shows in the missing `fetch` step.

**Used in:** [Covering scans](../../best-practices/indexing-and-performance.md#covering-scans).

### An index on a field with two values made a query slower than no index

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; each time is the median of five queries |
| Setup | 100,000 documents. `store` has 20 values, and `status` has 2 (two thirds of the documents are `'open'`). `WHERE store = 's1' AND status = 'open'` matches 3,300 documents. The query ran with different sets of indexes |

| Indexes | All 3,300 documents | With `total = 999` added, which matches nothing | With `LIMIT 50` |
|---|---|---|---|
| None (the query reads every document) | 104 to 116 ms | 92 to 104 ms | 1.2 to 1.3 ms |
| `status` only | 152 to 156 ms | 69 to 72 ms | 2.6 to 3.0 ms |
| `store` only | 22 to 23 ms | 13 ms | 1.2 to 1.3 ms |
| `store` and `status`, as two separate indexes | 65 to 67 ms | 27 to 30 ms | 5.1 to 5.6 ms |
| Composite `(store, status)` | 17 to 19 ms | 5.0 to 5.4 ms | 1.2 to 1.3 ms |

- An index on `status` alone made the query about 1.4 times slower than no index, and the planner still used it (`indexScan` in `EXPLAIN`).
- With separate indexes on `store` and `status`, the planner combined them (`intersectScan`), which was slower than the index on `store` alone.
- The composite index `(store, status)` was the fastest.
- With `LIMIT 50`, the query was fast even without an index: it reads from the start and stops after 50 documents.

**Used in:** [Index Usage Rules](../../best-practices/indexing-and-performance.md#index-usage-rules), [Where indexes live](../../best-practices/indexing-and-performance.md#where-indexes-live).

### Tombstones and evicted documents do not slow queries, but flagged documents do

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run showed the same tendency |
| Setup | Five collections, each with 1,000 live documents: one that only ever held those 1,000; one of 50,000 documents of which 49,000 were deleted with `DELETE`; one of 50,000 of which 49,000 were evicted with `EVICT`; one of 50,000 of which 49,000 were flagged with `isDeleted = true` and excluded with `coalesce(isDeleted, false) = false`; and one in which every document had `isDeleted`, with an index on `isDeleted`, and the 49,000 flagged ones were excluded with `isDeleted = false`. On each, we measured the median of seven runs of `COUNT(*)`, of a filter on a field without an index, and of a read by ID |

| Collection (1,000 live documents each) | `COUNT(*)` | Filter on a field without an index | Read by ID |
|---|---|---|---|
| Only 1,000 documents; 49,000 deleted (49,000 tombstones); 49,000 evicted | 0.1 to 0.2 ms | 1.1 to 1.3 ms | 0.1 to 0.2 ms |
| 49,000 flagged, excluded with `coalesce(isDeleted, false) = false` | 51 to 59 ms | 50 to 56 ms | 0.1 to 0.2 ms |
| 49,000 flagged, `isDeleted` on every document and indexed, excluded with `isDeleted = false` | 1.2 ms | 2.6 to 2.8 ms | 0.1 to 0.2 ms |

- The collections with 49,000 tombstones and with 49,000 evicted documents were as fast as the one that only ever held 1,000 documents.
- With the flag, `COUNT(*)` was more than 250 times and the filter about 45 times slower: every query also read the 49,000 flagged documents, which cost about 50 ms.
- With `isDeleted` on every document, an index on it, and `isDeleted = false` as the condition, the queries took 1 to 3 ms again.

**Used in:** [Indexing soft-delete filters](../../best-practices/deletion-and-storage.md#indexing-soft-delete-filters), [Choosing DELETE, Soft Delete, or EVICT](../../best-practices/deletion-and-storage.md#choosing-delete-soft-delete-or-evict).

### Constant query strings were not faster

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; each time is the median of three repetitions within a run |
| Setup | 1,000 `SELECT ... WHERE _id = ...` queries, once with a constant string and a parameter, and once with a new string for each value, with the value written into it |

- With a constant string and a parameter, the 1,000 queries took 124 to 128 ms; with a new string for each value, 108 to 109 ms. The constant string was not faster: it took 15 to 20 percent longer in every run.

**Not tested:** whether and when Ditto caches prepared statements.

**Used in:** [Query Scope and Execution](../../best-practices/indexing-and-performance.md#query-scope-and-execution).

### An observer of 5,000 documents was called several times later than one of 50

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs |
| Setup | One device without sync, 5,000 documents. Two observers: one of all documents, and one of `WHERE customerId = :c ORDER BY createdAt DESC LIMIT 50`. We measured the time from writing one document until each callback; each time is the median of the seven callbacks in a run |

- The observer of all 5,000 documents was called 24 to 31 ms after the write, and the observer of 50 documents after 4.4 to 5.3 ms, about 5 to 7 times earlier.

**Used in:** [Query Scope and Execution](../../best-practices/indexing-and-performance.md#query-scope-and-execution).

### Opening Ditto took the same time with an empty store and 100,000 documents

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs |
| Setup | An empty store, a store of 100,000 documents, and the same store with three indexes, each opened three times; then the first and the second query after opening, which returned 50 of the documents that match `store = 's1' AND status = 'open'` |

- `Ditto.open()` took 9 to 11 ms for every store: it does not depend on the number of documents or indexes.
- Without indexes, the first query after opening was as fast as the second (1 to 2 ms). With the indexes, the planner combined them, and the query took between 2 and 74 ms.

**Used in:** none yet.

## Memory Held by Query Results and Observers

### Large query results keep process memory after they are released

| | |
|---|---|
| Observed on | SDK 5.2.0, three runs. How `close()` changes the memory on SDK 5.3.1 is in [In JavaScript, close() on results and handles frees them, and later reads throw](javascript-sdk.md#in-javascript-close-on-results-and-handles-frees-them-and-later-reads-throw) |
| Setup | 20,000 documents of about 1 KB. The test held 10 results of `SELECT *` (200,000 rows in total), then read every `item.value`, then dropped the results. At each point, it ran garbage collection and then measured the process's resident memory (RSS) and the JavaScript heap |
| Documentation | The 5.2.0 release notes say that query results stay compact until they are read |

Resident memory (RSS) as the increase from the start; the JavaScript heap started at 7 MB. In MB:

| Point | RSS | JavaScript heap |
|---|---|---|
| Holding the results | +441 to 515 | About 100 |
| After reading every value | +743 to 784 | About 325 to 334 |
| After dropping the results and garbage collection | +745 to 784 | About 91 to 101 |

- After the results were dropped and garbage-collected, the process's RSS did not shrink. The JavaScript heap shrank, but not to its first 7 MB. Once a process has built a large result, expect its memory not to come back.
- Reading the values added about 1.1 KB per row to the JavaScript heap, about the size of a document.

**Not tested:** what remains in the JavaScript heap after the results are dropped.

**Used in:** [Large results](../../best-practices/dql.md#large-results).

### An observer of 200 documents grows memory on every callback

| | |
|---|---|
| Observed on | SDK 5.3.1, one run of 10 minutes of each setup; SDK 5.2.0 showed the same trend in three runs |
| Setup | Nine devices in separate processes, connected through a TCP hub. Two devices without observers kept updating their own 100 documents (each with a 200-byte string), one document every 40 ms each (together about 42 to 46 updates a second). Every device except the hub subscribed to the whole collection and had one of the following: no observer; an observer of all 200 documents (`SELECT * FROM soak`); the same observer with garbage collection forced every 30 seconds; an observer of one row that changes on every write (`SELECT _id, round FROM soak ORDER BY round DESC LIMIT 1`); an observer of 200 documents cancelled after 4 minutes and followed at once by a forced garbage collection; an observer registered with `registerObserverWithSignalNext` that never called `signalNext()`. No callback read its result; each only counted its calls. The RSS and JavaScript heap of each process were measured every 30 seconds, and the growth rates leave out the first 2 minutes. The increase per call is the least-squares slope of RSS against the number of calls. The second setup: every device had an observer of 200 documents, two devices updated every 20 ms, one device registered its subscription again every 5 seconds, and one device lost its connection for 2 seconds every 15 seconds |

After 10 minutes (RSS in MiB):

| Device | Calls per second | Increase per call | RSS at 10 minutes | Growth after the first 2 minutes (MiB per minute) |
|---|---|---|---|---|
| No observer | — | — | 158 | 1.0 |
| Observer of all 200 documents | 29 | 13.3 KiB | 515 | 22.3 |
| The same observer, garbage collection forced every 30 seconds | 29 | 14.3 KiB | 508 | 24.0 |
| Observer of one row that changes on every write | 25 | 1.3 KiB | 187 | 2.1 |
| Observer that never calls `signalNext()` | Once in 10 minutes | — | 161 | 2.2 |

- **The number of rows in the result matters**: the observer of one row was called almost as often as the observer of 200 documents, but grew about 10 times less per call. The observer of 200 documents grew by about 13 to 14 KiB per call (about 70 bytes per row), almost linearly for the 10 minutes. The callbacks did not read the result, so the growth does not come from values extracted in JavaScript. The JavaScript heap stayed at about 60 MiB or below; the growth is probably native memory.
- **Forcing garbage collection does not change it.**
- **Registering a subscription again and reconnecting do not change the growth**: in the second setup, with twice as many writes, every observer was called 29 times a second, and every device grew by 23 to 24 MiB per minute to 521 to 546 MiB, also the device that registered its subscription again every 5 seconds.
- **Cancelling stops the growth, and part of the memory returns later**: the observer cancelled at 4 minutes had grown the RSS to 386 MiB. The forced garbage collection right after the cancellation shrank the JavaScript heap from 54 to 23 MiB, but the RSS by only 4 MiB. At 10 minutes, the RSS was 283 MiB, still 125 MiB more than on the device without an observer.
- **Writers without observers also grow slowly**: the two devices that kept updating their documents grew by about 3 to 4 MiB per minute without any observer. We did not look for the cause. The hub, which had no observer, grew by 0.2 MiB per minute in the last 5 minutes.
- This growth is a different mechanism from the results that queue up in a Flutter observer's unconsumed `changes` stream (see [Store Observers in Flutter](../../best-practices/platforms/flutter.md#store-observers-in-flutter)).

**Not tested:** lower write rates, closer to those of real apps; callbacks that read the values; the relation to the size of the result in bytes rather than rows; mobile devices; runs longer than 10 minutes, and whether the growth levels off. Whether this is a leak cannot be said from a 10-minute observation, and what the retained memory holds was not examined.

**Used in:** [Query Scope and Execution](../../best-practices/indexing-and-performance.md#query-scope-and-execution).

## Load on a Hub

### Hub CPU per change grows with the number of connected devices

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs on a 14-core Mac; no other measurement ran at the same time |
| Setup | The hub and one watching device ran in separate processes; the writers were peers in the process that ran the test. Each writer subscribed only to its own document and wrote `UPDATE ... SET seq, at` at a fixed rate. The hub's TCP connection limit was 40. Each case was measured for 15 seconds. The hub's CPU is that of the hub process only, where 100% is one core. The watching device had an observer and also queried every 10 ms; the delay is the time until its observer saw a change |

| Connected writers | Writing devices × writes per second | Hub CPU | Delay, median / maximum |
|---|---|---|---|
| 1 | 1 × 5 | 6 to 7% | 12 to 13 ms / 14 to 20 ms |
| 5 | 5 × 5 | 22 to 29% | 43 to 50 ms / 57 to 69 ms |
| 10 | 10 × 5 | 39 to 49% | 25 to 30 ms / 68 to 119 ms |
| 20 | 20 × 5 | 87 to 93% | 51 to 53 ms / 91 to 102 ms |
| 30 | 30 × 5 | 177 to 188% | 107 to 108 ms / 268 to 374 ms |
| 30 | 30 × 20 (the Mac's CPU was heavily used) | 316 to 397% | 175 to 182 ms / 768 to 967 ms |
| 30 | 0 (connected only) | 25 to 34% | — |
| 30 | 1 × 5 | 50 to 64% | 15 to 20 ms / 104 to 123 ms |
| 30 | 5 × 5 | 96 to 110% | 25 to 35 ms / 122 to 157 ms |

- When one device wrote 5 times a second, the hub's CPU was 6 to 7% with that device as its only client and 50 to 64% with 30 devices connected, of which the 30 connections alone used 25 to 34%. The other writers did not subscribe to the changed document.
- When every connected device wrote, the hub's CPU grew with the number of devices, and faster from 20 to 30: from about 25% with 5 to about 90% with 20 and about 180% with 30.
- The hub's memory (RSS) grew by about 4 MiB per connected device (from about 109 MiB to about 220 MiB).
- When 30 devices wrote 20 times a second each (600 writes a second), the watching device skipped intermediate values: of about 9,000 changes, it saw 3,419 to 3,707. The final value of every writer reached the hub, and no writer's `seq` arrived out of order (see [Changes written in separate statements arrived in the order written](subscriptions-and-replication.md#changes-written-in-separate-statements-arrived-in-the-order-written)).
- The 30 writers ran in one process on the same Mac and used up to 6.6 cores. The delays may include the competition for CPU. The hub's CPU was measured for the hub process only.

**Not tested:** the number of observer callbacks on the watching device; delays without the writers competing with the hub for the same CPU.

**Used in:** [Transport Configuration](../../best-practices/setup-and-lifecycle.md#transport-configuration).
