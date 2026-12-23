# Upgrading to SDK 5.3

To upgrade, change the dependency to the latest 5.3 release (5.3.1 at the time of writing); most apps need no code changes. The [release notes](https://docs.ditto.live/release-notes) describe 5.3.0; Ditto had published none for 5.3.1 when we wrote this page, so statements about 5.3.1 that go beyond them come from our own runs. Apps on 5.3 sync with apps on earlier 5.x releases, so you can roll it out gradually; [Mixed Releases](#mixed-releases) describes what differs while you do.

## Changes in SDK 5.3

Review these changes when you upgrade from 5.2:

- **`GROUP BY` and numbers**: `1` and `1.0` are one group and count once in a `DISTINCT` aggregate. Queries on mixed numbers can return fewer groups (see [Integers and floats form one group, but SELECT DISTINCT returns both](observations/dql-behavior.md#integers-and-floats-form-one-group-but-select-distinct-returns-both)).
- **Long transactions are no longer logged by default**: `transaction_duration_before_logging_ms` went from 10,000 to 300,000, and `transaction_trace_interval_ms` from 5,000 to 0. A write that waits behind a transaction is logged instead. Monitoring that searches for the old messages needs new ones (see [Concurrency and Duration](../best-practices/transactions.md#concurrency-and-duration)).
- **Nested conditions**: the parser accepts less nesting than 5.2, down to 48 levels of right-nested `OR` in parentheses. Flat chains are not affected (see [Conditions fail at 48 to 98 levels of nesting](observations/dql-behavior.md#conditions-fail-at-48-to-98-levels-of-nesting)).
- **DQL strings**: `'O''Reilly'` is accepted. Backslash escapes that DQL does not know, such as `\q`, and `\'` in a double-quoted string still work but are deprecated and will become errors (see [Unrecognized backslash escapes lose the backslash without an error](observations/dql-behavior.md#unrecognized-backslash-escapes-lose-the-backslash-without-an-error)).
- **Login errors**: `login` reports whether the credentials were rejected or the failure may be temporary. In Swift, the `login` functions with a completion handler and the `failedToAuthenticate` reason are deprecated; use `try await login(token:provider:)` (see [Authentication](../best-practices/setup-and-lifecycle.md#authentication)).
- **JavaScript**: `DittoEncryptionKey.destroy()` returns a promise, and `Observer.isStopped`, which was inverted, is correct; remove code that compensated for it. On Node.js, `attachment.copyToPath()` rejects when the file exists, where earlier releases replaced it (see [In JavaScript, copyToPath() rejects when the file exists](observations/javascript-sdk.md#in-javascript-copytopath-rejects-when-the-file-exists)).
- **Bluetooth LE connection limit**: `mesh_chooser_max_ble_connections` (4) caps inbound and outbound connections together and replaces `mesh_chooser_max_active_ble_clients`, which still applies when the new parameter is not set.
- **Custom discovery identifiers**: devices find each other only when their custom Bluetooth LE UUIDs or Wi-Fi Aware values match, so roll them out to the whole fleet. With `transports_mdns_omit_product_markers`, devices on earlier releases cannot discover the renamed ones.
- **Data Streams (preview)**: a compressed message that expands beyond 16 MiB closes the stream, also when an earlier release sent it.
- **Kotlin negative integers**: 5.3 encodes them correctly in DQL arguments. A release that did not may have stored `-5` as `-6`; upgrading does not correct stored values (see [Issues Fixed Since Earlier Releases](#issues-fixed-since-earlier-releases)).

If you upgrade from 5.1 or earlier, also review these changes of 5.2:

- **`_id` in observer rows**: the rows of an observer have an `_id` only when the query projects it, except with Flutter's `registerObserver` (see [Observer rows include _id only when it is projected, except with Flutter's registerObserver](observations/observer-behavior.md#observer-rows-include-_id-only-when-it-is-projected-except-with-flutters-registerobserver)). Project `_id` wherever you diff or key rows.
- **Request history**: it keeps 128 entries instead of 4,096 and, by default, only queries of about 10 seconds or more. Set `DQL_REQUEST_HISTORY_SIZE` and `DQL_REQUEST_HISTORY_QUALIFIERS` if your diagnostics need more (see [The request history records queries of about 10 seconds or more by default](observations/configuration-and-diagnostics.md#the-request-history-records-queries-of-about-10-seconds-or-more-by-default)).
- **Flutter persistence directory**: the default root is the application support directory. With `persistenceDirectory: null`, existing data is still found; a relative path no longer finds the data that 5.1 stored under the documents directory, so pass the absolute path (see [In Flutter, a relative persistenceDirectory resolves under application support, and data of SDK 5.1 stays behind](observations/flutter-sdk.md#in-flutter-a-relative-persistencedirectory-resolves-under-application-support-and-data-of-sdk-51-stays-behind)).
- **Observers on virtual collections** fire when the data changes instead of on a timer. Code that relied on periodic callbacks should query on its own schedule. Observers on `system:system_info` still fire often (see [Observers of system:system_info keep firing while nothing changes](observations/observer-behavior.md#observers-of-systemsystem_info-keep-firing-while-nothing-changes)).
- **Android permissions**: `DittoSyncPermissions.requiredPermissions()` no longer includes the permissions for multicast (see [Multicast (Beta)](../best-practices/setup-and-lifecycle.md#multicast-beta)).
- **Kotlin attachments**: `newAttachment` takes its metadata as `Map<String, String>`; the overloads with `Map<String, Any?>` are deprecated and throw for values that are not strings.
- **Swift `close()`**: the 5.2.0 release notes announce one, but the package has none, on 5.3.1 either (see [In Swift, Ditto has no close() method](observations/swift-sdk.md#in-swift-ditto-has-no-close-method)).

## Features by Release

The guide describes SDK 5.3 and does not mark which release introduced a feature. If an app, or a device in the field, runs an earlier release, check this list first.

| Release | Features |
|---|---|
| 5.3 | [Subscription priority](../best-practices/sync-and-subscriptions.md#subscription-priority) and `documents.per_priority_status`; [encryption at rest](../best-practices/security.md#data-at-rest), `Ditto.deleteStore()`, and `close()` on results and handles in JavaScript; classified login errors; `isAttachmentAvailableLocally` in Kotlin; `''` in DQL strings; the `mesh_chooser_max_ble_connections`, `store_cache_document_count`, `transaction_duration_before_info_logging_ms`, and `transaction_duration_before_warning_ms` parameters, and custom discovery identifiers |
| 5.2 | `DittoConfig.systemParameters` and the named `DittoConfig` form in JavaScript; [support bundles](../best-practices/logging-and-observability.md#support-bundles); `system:sync_degradations`; WAL values in [Monitoring Storage](../best-practices/deletion-and-storage.md#monitoring-storage); `store.observers` in every SDK; the cleanup function of `logout`; encryption at rest in Swift and Kotlin |
| 5.1 | [`JOIN`](../best-practices/dql.md#joining-collections), `INSERT ... SELECT`, [`RETURNING`](../best-practices/dql.md#returning), expressions in `SET` such as `n = n - 1`, `USE IDS` in `DELETE` and `EVICT`, [`ADVISE`](../best-practices/indexing-and-performance.md#advise), composite indexes; the observer APIs with [backpressure](../best-practices/observers.md#backpressure); [certificate revocation](../best-practices/security.md#certificate-revocation); [multicast (beta)](../best-practices/setup-and-lifecycle.md#multicast-beta); transport conditions; the `object_size` and `serialize_json` functions |

## Issues Fixed Since Earlier Releases

SDK 5.3.1 does not have these issues; a device that still runs an earlier release does. "Until" names the last release that has the issue.

**Wrong results without an error**

| Issue | Until | What to do on those releases |
|---|---|---|
| `ANY` or `EVERY ... SATISFIES` over a parameter or a literal array returns no rows in a local query | 5.2.0 | Use `IN`, or test the condition in your code |
| `HAVING` on a group key, such as `HAVING flag = true`, returns no rows | 5.2.0 | Filter in `WHERE` |
| A `JOIN` whose `WHERE` combines fields of both collections in one operand, such as `a.n + b.m >= 10`, ignores the condition | 5.2.0 | Test it in your code |
| Several `IN` conditions with six or more values each in one statement are not all evaluated | 5.2.0 | Split the statement |
| `DELETE` or `EVICT` with `USE IDS` and no other condition removes nothing | 5.1.0 | `WHERE _id IN :ids` |
| A composite index that mixes `ASC` and `DESC` keys returns rows in the wrong order, and `ORDER BY` on a projected field is ignored in an index plan | 5.1.0 | Index keys in one direction; `SELECT *` for sorted queries |
| `ANY ... SATISFIES` with a condition on several properties matches every document in `WHERE` | 5.1.0 | Select the candidates and test them in your code |
| A comparison with the constant on the left, such as `1 < a`, returns wrong rows through an index | 5.1.0 | Write the field on the left |
| Kotlin and Java store and compare negative integers inside map arguments as one less; Swift stores booleans of `JSONSerialization` as `0` and `1` | 5.1.0 | Find and correct the stored values; upgrading does not |

**Failures and hangs**

| Issue | Until | What to do on those releases |
|---|---|---|
| Flutter: `close()` while a transaction is open stops the isolate for good | 5.2.0 | End transactions before `close()` |
| Flutter: opening and closing Ditto repeatedly in one process can hang after subscriptions or transactions were garbage-collected | 5.2.0 only | Keep one instance per process |
| Flutter: a hot restart can crash the app while observers or handlers are active | 5.2.0 | Restart the app instead |
| Kotlin: `store.execute` blocks its thread, so 64 writes behind a transaction on `Dispatchers.IO` stop it | 5.2.0 | Bound the number of parallel writes |
| Swift: as many writes as the Mac has cores, waiting behind a transaction, stop every task | 5.2.0 | Await writes one after another |
| Swift: a malformed attachment token ends the app | 5.2.0 | Pass only tokens that Ditto returned |
| Thousands of `NOT` or unary minus in a row end the process | 5.2.0 | Do not build conditions from unbounded input |
| An attachment of zero bytes cannot be fetched | 5.2.0 | Do not store empty attachments |
| Long `AND` or `OR` chains in a `SELECT` (15,000 terms on one Mac) end the process | 5.1.0 | `IN :values` |
| With dozens of observers active at once, changes stop reaching any of them | 5.1.0 | Do not register one observer per row |
| `INSERT` into an indexed collection that was empty before an upgrade from 5.0 to 5.1.0 fails with `no such table`, also after a later upgrade | Stores migrated by 5.1.0 | Drop and re-create the index (see [An index broken by the migration to 5.1.0 stays broken on later releases](observations/dql-behavior.md#an-index-broken-by-the-migration-to-510-stays-broken-on-later-releases)) |
| Peers that authenticate right after a certificate revocation was created are rejected | 5.1.0 | Authenticate again later |

## Mixed Releases

Apps on 5.3 sync with apps on earlier releases. In our testing, peers on 5.3.1 and 5.2.0, 5.1.0, or 5.0.3 synced in both directions, merged concurrent edits to the same documents as on a single release, and fetched attachments from each other (see [Peers on different releases merged to the same documents](observations/merge-behavior.md#peers-on-different-releases-merged-to-the-same-documents)). Each peer saw the other's `dittoSdkVersion` in its presence graph, which helps to find the devices that still run an older release (see [Presence shows each peer's SDK version](observations/connections-and-presence.md#presence-shows-each-peers-sdk-version)).

These results differ while releases are mixed:

- **Subscription priority**: a subscription of an earlier release counts as `normal`.
- **A merge that pushes a document over the hard size limit**: a device on 5.2 or 5.3 keeps only its own part, a device on 5.1.0 keeps the oversized document and cannot update it, and a device on 5.0.3 keeps it and can still update it. The protection is the same on every release: keep documents far below the limit (see [Document Size Limits](../best-practices/data-modeling.md#document-size-limits)).
- **Deeply nested documents**: a device on 5.0.3 ends its process when it queries a collection that holds a document 30 or more levels deep, and a device on 5.2.0 when it receives one of hundreds of levels (see [Very deep documents end a peer's process during sync](observations/documents-and-limits.md#very-deep-documents-end-a-peers-process-during-sync)). Keep nesting shallow (see [Flat or nested](../best-practices/data-modeling.md#flat-or-nested)).

## Rolling Back

SDK 5.2 and 5.3 do not change the store format by default, so an app can go back from 5.3 to 5.2 or 5.1 without special steps. The opt-in staged sync writes of 5.3 are the exception: `store_version = 4` changes the format, so do not set it while you may still need to roll back. To go back to 5.0 or v4, go through SDK 5.0.2 or later (or 4.14.6 or later), which convert the 5.1 index format back (see [Upgrading and downgrading](../best-practices/indexing-and-performance.md#upgrading-and-downgrading)). In our testing, a store moved between 5.1.0, 5.2.0, and 5.3.1 in both directions kept its documents and indexes, and on 5.0.3 a composite index became single-field indexes (see [An index broken by the migration to 5.1.0 stays broken on later releases](observations/dql-behavior.md#an-index-broken-by-the-migration-to-510-stays-broken-on-later-releases)). As with any upgrade, test the procedure with representative application data before you deploy it.
