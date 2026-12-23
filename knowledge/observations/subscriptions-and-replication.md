# Subscriptions and Replication

How Ditto decides what to send to a device, and how the data gets there: which documents a subscription delivers and what registering one costs, how relays, hubs, and devices that move between sites pass documents on, how an initial sync arrives, in what order and how completely changes arrive, how much traffic sync produces, what happens to a write when sync stops or Ditto closes, what the list of subscriptions shows, and how quickly the sync status follows a disconnection. How the tests were run, and what they did not cover, is described in [How We Tested](how-we-tested.md). The rules that follow from these observations are in [Subscription Lifecycle](../../best-practices/sync-and-subscriptions.md#subscription-lifecycle), [Scope subscriptions to what the device needs](../../best-practices/sync-and-subscriptions.md#scope-subscriptions-to-what-the-device-needs), [Multi-hop relay](../../best-practices/sync-and-subscriptions.md#multi-hop-relay), [Sync Scopes](../../best-practices/sync-and-subscriptions.md#sync-scopes), [Monitoring Sync Status](../../best-practices/sync-and-subscriptions.md#monitoring-sync-status), [Transactions and Sync](../../best-practices/transactions.md#transactions-and-sync), [Starting and Stopping Sync](../../best-practices/setup-and-lifecycle.md#starting-and-stopping-sync), and [Resource Cleanup and Shutdown](../../best-practices/setup-and-lifecycle.md#resource-cleanup-and-shutdown).

**In brief**

- The device that sends the data evaluates a subscription's `WHERE` clause like a local query. A `LIMIT` bounds only the first download, and a document that stops matching stays on the receiving device as a frozen copy ([The sending peer evaluates a subscription's WHERE clause like a local query](#the-sending-peer-evaluates-a-subscriptions-where-clause-like-a-local-query), [A LIMIT in a subscription limits only the first download](#a-limit-in-a-subscription-limits-only-the-first-download), [Documents that leave a subscription stay as frozen copies](#documents-that-leave-a-subscription-stay-as-frozen-copies)).
- Sync scopes, relays with narrower subscriptions, rewrites of the current value, and peers with different strict-mode settings behaved as the guide describes ([Sync scopes behaved as documented](#sync-scopes-behaved-as-documented), [Relay, rewrite, and subscription behavior of the guide held](#relay-rewrite-and-subscription-behavior-of-the-guide-held)).
- Subscriptions are not stored: a device that reopens its directory still sends its own changes, but it receives nothing until it registers its subscriptions again ([Subscriptions are not stored in the persistence directory](#subscriptions-are-not-stored-in-the-persistence-directory)).
- Each new subscription makes the device that holds the data read the whole collection, also with an index or a filter on `_id`. A set registered together costs a fraction of the same set registered one by one, and the number of subscriptions does not change the transfer ([Each new subscription makes the data holder read the whole collection](#each-new-subscription-makes-the-data-holder-read-the-whole-collection), [The number of subscriptions did not change the transfer](#the-number-of-subscriptions-did-not-change-the-transfer)).
- A relay forwards only the documents that it holds, also when it carries them between sites that never connect, and a new, empty hub recovers what its clients hold ([A relay forwards only the documents that it holds](#a-relay-forwards-only-the-documents-that-it-holds), [Devices that move between sites carry documents and deletions](#devices-that-move-between-sites-carry-documents-and-deletions), [A new, empty hub recovers the data from its clients](#a-new-empty-hub-recovers-the-data-from-its-clients)).
- With two relays, sync continued when one of them stopped, if the remaining relay subscribed to the data, and each relay hop added about 2 to 5 ms on one machine ([With two relays that both subscribe, sync continued when one of them stopped](#with-two-relays-that-both-subscribe-sync-continued-when-one-of-them-stopped), [Each relay hop added about 2 to 5 ms](#each-relay-hop-added-about-2-to-5-ms)).
- An initial sync appears on the receiving device all at once, resumes where it stopped after `sync.stop()` and `sync.start()`, and holds up that device's other sync until it completes ([An initial sync appears on the receiving device all at once](#an-initial-sync-appears-on-the-receiving-device-all-at-once), [An initial sync stopped with sync.stop() resumes where it stopped](#an-initial-sync-stopped-with-syncstop-resumes-where-it-stopped), [A large initial sync holds up the device's other sync](#a-large-initial-sync-holds-up-the-devices-other-sync)).
- Over a slow link, subscriptions with a higher priority complete first, but a `High` change waits for a transfer that is already running, sustained `High` traffic stops a `Bulk` subscription, and a transaction whose documents have different priorities appears in parts ([Higher-priority subscriptions complete their first sync first](#higher-priority-subscriptions-complete-their-first-sync-first), [A change with High priority waits for a transfer that is already running](#a-change-with-high-priority-waits-for-a-transfer-that-is-already-running), [Sustained High traffic stops a Bulk subscription](#sustained-high-traffic-stops-a-bulk-subscription), [Different priorities show a transaction in parts](#different-priorities-show-a-transaction-in-parts), [Every SDK reports the priority of a subscription, normal by default](#every-sdk-reports-the-priority-of-a-subscription-normal-by-default)).
- Changes written in separate statements arrived in the order written, and large transactions and statements arrived at once, except when a faster relay with narrower subscriptions delivered part of them first ([Changes written in separate statements arrived in the order written](#changes-written-in-separate-statements-arrived-in-the-order-written), [Large transactions and statements arrived all at once](#large-transactions-and-statements-arrived-all-at-once), [A fast relay with narrower subscriptions can show part of a transaction](#a-fast-relay-with-narrower-subscriptions-can-show-part-of-a-transaction)).
- Sync sends compressed, field-level changes of the current state. In a full mesh, a device receives each new document from several neighbors, and when many devices that receive each other's changes reconnect at once with offline changes, the time until all of them agree grows faster than their number ([Sync traffic is compressed and carries field-level changes](#sync-traffic-is-compressed-and-carries-field-level-changes), [In a full mesh, a new document arrives from nearly every neighbor](#in-a-full-mesh-a-new-document-arrives-from-nearly-every-neighbor), [Convergence after simultaneous reconnects grew faster than the number of devices](#convergence-after-simultaneous-reconnects-grew-faster-than-the-number-of-devices)).
- After many offline updates of one field, only the current value syncs: 1,000 updates cost about as much as one ([Only the current state syncs after offline edits](#only-the-current-state-syncs-after-offline-edits)).
- `close()` and `sync.stop()` do not wait for changes that are still being sent ([A write made right before close or stop may not leave the device](#a-write-made-right-before-close-or-stop-may-not-leave-the-device)).
- Starting and stopping sync behaved as documented, and a change written right after another device stopped sync did not reach it ([Starting and stopping sync behaved as documented](#starting-and-stopping-sync-behaved-as-documented), [A change written right after another device stops sync did not reach it](#a-change-written-right-after-another-device-stops-sync-did-not-reach-it)).
- What each SDK returns for the arguments of a listed subscription that was registered without arguments is on the SDK pages: [Flutter SDK Behavior](flutter-sdk.md), [JavaScript SDK Behavior](javascript-sdk.md), [Kotlin SDK Behavior](kotlin-sdk.md), and [Swift SDK Behavior](swift-sdk.md).
- `sync_session_status` keeps showing `Connected` for about 73 seconds after a peer stops sync or closes Ditto, and a statement that changed nothing is confirmed only with the next sync exchange, up to about 27 seconds later ([The sync session status lags about 73 seconds behind a peer that stops sync or closes](#the-sync-session-status-lags-about-73-seconds-behind-a-peer-that-stops-sync-or-closes), [An empty commit is confirmed only with the next sync exchange](#an-empty-commit-is-confirmed-only-with-the-next-sync-exchange)).


## What a Subscription Delivers

### The sending peer evaluates a subscription's WHERE clause like a local query

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs. The checks of rejected features, of composite IDs, and of directives: SDK 5.1.0 and 5.2.0, one run each |
| Setup | 16 conditions. The sending device held four documents whose `status` was `'open'`, `'closed'`, missing, and `null`. For each condition, a receiving device subscribed with it, and we compared the documents it received with the result of the same condition as a local query on the sending device |

- For every condition, the documents that arrived were exactly those that the same condition returned as a local query on the sending device:
  - `status != 'closed'`, `NOT (status = 'closed')`, and `status NOT IN :list` delivered only the `'open'` document. The document without `status` and the document with `null` did not arrive (see [MISSING and NULL](../../best-practices/dql.md#missing-and-null)). On the receiving device, a missing field therefore looks like data that does not sync.
  - `status IS NOT NULL` also delivered the document without `status`, as a local query returns it.
  - Nested paths (`a.b = 1`), `array_contains(tags, 'x')`, `'x' IN tags`, `lower(name) = 'apple'`, `LIKE 'A%'`, comparisons of ISO strings, and `_id IN :ids` were accepted in subscriptions and delivered the same documents as the local query.
  - A value of another type (`n` as the string `'5'`) did not match `n > 4` and did not arrive.
- **Rejected features**: projections, aggregates, `DISTINCT *`, `GROUP BY`, `JOIN`, `USE IDS`, `LIMIT` and `ORDER BY`, and statements other than `SELECT` were rejected with exactly the error messages listed in [Subscription Rules](../../best-practices/sync-and-subscriptions.md#subscription-rules). A syntax error, a missing argument, and an unknown function also throw when `registerSubscription` is called; such a subscription is never registered silently without delivering anything. A projection combined with `DISTINCT` or `GROUP BY` reports the projection error first. A subscription to a `system:` collection is registered.
- **Part of a composite ID**: a subscription with `WHERE _id.storeId = :s` delivered only the documents of that store. A document whose `_id` is a string and that holds the same `storeId` in another field did not arrive. `CREATE INDEX ... (_id.storeId)` also works, and the local query then uses an index scan.
- **Directives**: subscriptions with directives (`USE INDEX 'idx_status'`, `USE INDEX ''`, `/*+ {...} */`, and `USE INDEX 'nope'` for an index that does not exist) were registered without an error. Each registered on its own peer, every one of them delivered only the matching document, the one `open` document. A directive in a subscription does not break it.

**Used in:** [Subscription Rules](../../best-practices/sync-and-subscriptions.md#subscription-rules), [Testing Subscription Rules](../../best-practices/testing.md#testing-subscription-rules), [Composite IDs for permission scoping and grouping](../../best-practices/data-modeling.md#composite-ids-for-permission-scoping-and-grouping), [Directives](../../best-practices/indexing-and-performance.md#directives).

### A LIMIT in a subscription limits only the first download

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | The sending device held ten documents, `i01` to `i10`, with `rank` 1 to 10. The receiving device set `DQL_RESTRICT_SUBSCRIPTIONS` to `false` and subscribed with `SELECT * FROM items ORDER BY rank LIMIT 3`. After the first sync, the sending device inserted `i11` and `i12` and updated `i09` |

- The first sync delivered only the three documents `i01` to `i03`.
- The documents created afterwards (`i11` and `i12`) and the updated `i09`, which was outside the first three, arrived as well. The receiving device ended with `["i01","i02","i03","i09","i11","i12"]`.

**Used in:** [LIMIT and ORDER BY in subscriptions](../../best-practices/sync-and-subscriptions.md#limit-and-order-by-in-subscriptions).

### Documents that leave a subscription stay as frozen copies

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | The receiving device subscribed to `status = 'open'` and received the document `{"status": "open", "title": "v1"}`. The writer changed `status` to `'closed'`, then changed `title`, and then deleted the document, waiting 10 seconds after each of the last two steps |

- The change to `closed` arrived. Neither the later change of `title` nor the deletion arrived: the document stayed on the receiving device as `{"status": "closed", "title": "v1"}`.

**Used in:** [Multi-hop relay](../../best-practices/sync-and-subscriptions.md#multi-hop-relay).

### Subscriptions are not stored in the persistence directory

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result. The checks after `cancel()` and after stopping and starting sync: SDK 5.1.0 and 5.2.0, one run each |
| Setup | A hub and a client, both subscribed to the whole collection. The client received a document and closed Ditto. While it was closed, the hub updated that document and inserted a new one. The client opened the same directory again without registering its subscription, reconnected, and wrote a new document of its own. 8 seconds later, it registered the subscription again |

- After `close()`, the reopened directory had no subscriptions: `ditto.sync.subscriptions` was empty, against one entry before closing.
- **Before the subscription was registered again**: neither the update of the document that the client held nor the new document arrived within 8 seconds. The client kept reading the earlier value, without an error or a warning: the same state as a frozen copy (see [Documents that leave a subscription stay as frozen copies](#documents-that-leave-a-subscription-stay-as-frozen-copies)).
- The document that the client wrote reached the hub, although the client had no subscription. Whether a change travels depends on the subscriptions of the receiving device.
- After the client registered the subscription again, the update and the new document both arrived within about 110 ms.

**Used in:** [Subscription Lifecycle](../../best-practices/sync-and-subscriptions.md#subscription-lifecycle).

### Sync scopes behaved as documented

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | The sending device held documents in a collection `drafts`, which it gave a sync scope, and in a collection `shared` without a scope; another Small Peer subscribed to both. The scopes were set with `ALTER SYSTEM SET USER_COLLECTION_SYNC_SCOPES` before `sync.start()` |
| Documentation | Ditto's [sync scopes documentation](https://docs.ditto.live/sdk/latest/sync/sync-scopes) describes the four scopes, says that a collection's scope is checked when a device sends data and can stop it even when the data matches the other peer's subscription, and says to set `USER_COLLECTION_SYNC_SCOPES` before `ditto.sync.start()` |

| Scope of `drafts` on the sending device | Did the other Small Peer receive `drafts`? |
|---|---|
| `LocalPeerOnly` | No, not within 10 seconds, although it subscribed |
| `BigPeerOnly` | No, not within 10 seconds, although it subscribed |
| `SmallPeersOnly` | Yes |

- `shared`, which had no scope, arrived in every case.
- When only the receiving device set `drafts` to `LocalPeerOnly`, it still received the documents: a scope takes effect on the device that sends.
- When the sending device set `LocalPeerOnly` while sync was running, neither later updates of documents it had already sent nor new documents arrived: the copies already sent stayed as frozen copies.
- A second `ALTER SYSTEM SET USER_COLLECTION_SYNC_SCOPES` that left out `drafts` replaced the whole map with `{"shared": "LocalPeerOnly"}`, and updates of `drafts` arrived again right away.
- A collection name that starts with `__`, such as `__presence`, was rejected with `Key "__presence" failed validation with predicate Not(StartsWith("__"))`.

**Used in:** [Sync Scopes](../../best-practices/sync-and-subscriptions.md#sync-scopes).

### Relay, rewrite, and subscription behavior of the guide held

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | Five separate checks, one for each item below |
| Documentation | A comment in the JavaScript SDK's type definitions describes the sync group as "This is an optimization, not a security control" |

- **A relay with a narrower subscription**: when the relay subscribed only to `ta`, a device behind it received only `ta`, although `ta` and `tb` were written in one transaction. When the relay also subscribed to `tb`, `tb` arrived within about 0.1 seconds.
- **Rewriting the current value**: an `UPDATE` and a `DO UPDATE` that wrote the current value called a `SELECT *` observer on the other device once. `DO UPDATE_LOCAL_DIFF`, and an `UPDATE` whose `WHERE ... != :status` left out the documents that would not change, did not call it.
- **Peers with different strict-mode settings**: a nested `SET` on the strict peer failed with `Unsupported DML operation on REGISTER field "obj"`. After the non-strict peer ran `SET obj.c = 3`, an undeclared `SELECT` on the strict peer showed the REGISTER value `{a: 1, b: 1}`, while the non-strict peer showed the MAP value `{c: 3}`: the same field held two values side by side. A map written by the non-strict peer did not appear in an undeclared `SELECT *` on the strict peer. After concurrent edits, the two peers still showed different values.
- **Sync groups**: peers in sync groups 1 and 2 synced when they were connected explicitly over TCP.
- **Duplicate subscriptions**: two registrations of the same subscription appeared as two entries in `subscriptions`. Sync continued after one of them was cancelled and stopped when both were. The documents already received stayed after the cancel.

**Used in:** [Transactions and Sync](../../best-practices/transactions.md#transactions-and-sync), [Prefer field-level updates over whole-document rewrites](../../best-practices/dql.md#prefer-field-level-updates-over-whole-document-rewrites), [Peers with different settings](../../best-practices/data-modeling.md#peers-with-different-settings), [Transport Configuration](../../best-practices/setup-and-lifecycle.md#transport-configuration), [Subscription Lifecycle](../../best-practices/sync-and-subscriptions.md#subscription-lifecycle), [Cancelling subscriptions and local data](../../best-practices/sync-and-subscriptions.md#cancelling-subscriptions-and-local-data).

## The Cost of Registering Subscriptions

### The number of subscriptions did not change the transfer

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs |
| Setup | 300 documents with 1 KB of random content each. The receiving device registered its subscriptions before it started sync, and a TCP relay between the two devices (see [How We Tested](how-we-tested.md#test-environment)) counted the bytes |

- With 300 subscriptions with `_id = :id`, with one subscription with `_id IN :ids`, and with one subscription for the whole collection, the first sync took 202 to 304 ms and 318 to 320 KiB. An update of all 300 documents took 107 to 113 ms and 9.2 to 9.5 KiB. Five idle seconds carried 0.1 KiB in every case.
- Registering the 300 subscriptions took 8 to 9 ms.
- When the sending device holds a large collection, the number of subscriptions does cost. On a hub with 50,000 documents, each subscription that a connected device added made the hub read the whole collection again, for about 0.15 seconds of CPU for the device's first customer subscription and about 0.24 seconds for its tenth (see [Each new subscription makes the data holder read the whole collection](#each-new-subscription-makes-the-data-holder-read-the-whole-collection)). The 300 subscriptions here were registered before sync started, on a collection of 300 documents, so that cost did not show.

**Not tested:** thousands of subscriptions, and sync with Ditto Server.

**Used in:** [Subscription Lifecycle](../../best-practices/sync-and-subscriptions.md#subscription-lifecycle).

### Each new subscription makes the data holder read the whole collection

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs, on a 14-core Mac |
| Setup | A hub and a device, each in its own process, connected directly over TCP, and started again for each case. The hub held orders with 200 bytes of random content, 50 per customer, 50,000 or 200,000 in total; with 50,000, we compared the hub with and without an index on `customerId`. The device registered `SELECT * FROM orders WHERE customerId = :c` one at a time. We measured the time until the 50 documents of a customer had arrived, and the CPU time of the hub's process until 1 second after that |

The hub's CPU time and, where given, the time until the documents had arrived. The CPU time includes 1 to 1.5 seconds of idle time in each measurement (4 to 22 ms per second):

| Case | 50,000 documents | 50,000 documents, index on `customerId` | 200,000 documents |
|---|---|---|---|
| The same query run on the hub (median query time) | 48 to 62 ms | 0.9 to 1.1 ms (`EXPLAIN` shows `indexScan`) | 195 to 308 ms |
| A subscription that matches nothing (the device's first subscription) | 119 to 163 ms | 99 to 124 ms | 408 to 443 ms |
| The first customer subscription (the device's second) | CPU 139 to 160 ms; 50 documents after 119 to 132 ms | CPU 132 to 156 ms; 106 to 121 ms | CPU 462 to 498 ms; 394 to 409 ms |
| The tenth customer subscription (the device's eleventh) | CPU 234 to 255 ms; 211 to 258 ms | CPU 239 to 258 ms; 233 to 248 ms | CPU 886 to 942 ms; 824 to 873 ms |
| Ten registered one at a time, total | CPU 1.9 to 2.0 s; 500 documents after 1.8 to 1.9 s | CPU 1.9 s; 1.8 s | CPU 6.7 to 7.3 s; 6.1 to 7.4 s |
| Ten registered at the same time by a connected device | CPU 343 to 381 ms; 500 documents after 325 to 355 ms | CPU 333 to 347 ms; 313 to 336 ms | CPU 1,231 to 1,259 ms; 1,116 to 1,139 ms |
| Ten registered before sync started | CPU 283 to 318 ms; 272 to 292 ms | CPU 290 to 319 ms; 252 to 279 ms | CPU 896 to 940 ms; 853 to 880 ms |
| The same subscription registered again by the same device | 7 to 20 ms | 5 to 15 ms | 4 to 14 ms |
| The first subscription of a second device, with the same condition | 104 to 127 ms | 107 to 128 ms | 405 to 421 ms |
| Cancelling one subscription (of 14, one of them a duplicate of another) | 7 to 19 ms | 7 to 21 ms | 8 to 21 ms |
| The device, with the remaining 13 subscriptions (12 distinct), reconnects after a 2-second disconnection, during which one new order was written | 65 to 116 ms | 94 to 118 ms | 60 to 106 ms |

- **An index does not change how a subscription is served.** The index on `customerId` made the query on the hub about 50 times faster, but the time and the CPU for serving the subscriptions were the same as without it. Subscriptions do not use indexes.
- **The cost is proportional to the size of the collection.** Even a subscription that matched nothing cost 0.12 to 0.16 seconds of CPU with 50,000 documents and 0.41 to 0.44 seconds with 200,000, about 2 µs per document. Nearly all of the cost is reading the collection again, not sending the 50 documents.
- **The cost grows with the number of the device's subscriptions.** Each added subscription raised the hub's CPU by about 10 ms with 50,000 documents and by about 47 ms with 200,000. The subscriptions of other devices do not count: the first subscription of a second device cost as much as a device's first, although the first device held 11 subscriptions. We think the hub reads the whole collection again, with the combined condition of all of that device's subscriptions, every time the device adds one.
- **Filtering by `_id` does not avoid it.** After its customer subscriptions, the device registered `_id = :id` (one document) and `_id IN :ids` (50 documents): with 50,000 documents they cost 258 to 326 ms and 339 to 403 ms of CPU, no less than a customer subscription at the same position.
- **Registering together costs a fraction.** Registered at the same time, ten subscriptions cost about a fifth of the CPU of registering them one at a time, and registered before sync started, about a seventh.
- **Registering the same subscription again, and cancelling one, cost almost nothing.**
- **Reconnecting does not repeat the read.** When a device with 13 subscriptions reconnected after a 2-second disconnection, the hub used less CPU than one read of the collection.

**Not tested:** a hub with more than one collection (whether the documents of other collections add to the cost); more than one hub, or more than four devices; Ditto Server as the device that holds the data; whether the size of the documents (200 bytes here) or the number of their fields changes the cost per document; long disconnections; and a device restart, after which the device registers its subscriptions again (see [Subscriptions are not stored in the persistence directory](#subscriptions-are-not-stored-in-the-persistence-directory)). We think a restart resembles the case of subscriptions registered before sync starts.

**Used in:** [Subscription Lifecycle](../../best-practices/sync-and-subscriptions.md#subscription-lifecycle), [Where indexes live](../../best-practices/indexing-and-performance.md#where-indexes-live).

## Relays, Hubs, and Carriers

### A relay forwards only the documents that it holds

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | Four peers in a line, 0–1–2–3, each connected only to the previous one |
| Documentation | Ditto's [glossary](https://docs.ditto.live/home/glossary#multi-hop-sync) says that an intermediate device can relay only documents that it has in its local store, so that a device whose subscription is too narrow cannot relay the documents it does not store |

- When every peer subscribed to the whole collection, an insert, an edit, and a `DELETE` on one end passed the three hops and reached the other end in about 0.1 seconds (we checked every 0.1 seconds).
- When the two peers in the middle subscribed only to `status = 'open'`, a document that had never been open did not reach the far end. An open document arrived, and so did the change that closed it, but edits made after it was closed did not arrive within 8 seconds. When the document was opened again, it arrived in its latest state (`status: 'open', v: 3`).

**Used in:** [Multi-hop relay](../../best-practices/sync-and-subscriptions.md#multi-hop-relay).

### With two relays that both subscribe, sync continued when one of them stopped

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs of each case |
| Setup | Devices A and C each connected over TCP to two relays, B and D; A and C were not connected to each other. Each of the four ran in its own process. A rewrote the same document, and we measured the time until C had the new value (C read every 20 ms, so the times include up to 20 ms for that). B was then suspended with SIGSTOP, like an app that stops with its connections open, and later killed with SIGKILL |

- **All four devices subscribed**: while both relays ran, after B was suspended, and after B was killed, updates reached C in about 30 ms. The first update after the suspension and the first after the kill were not slower. 12 seconds after the suspension, B was no longer in C's presence graph (see [A suspended device leaves the presence graph after about 9 seconds](connections-and-presence.md#a-suspended-device-leaves-the-presence-graph-after-about-9-seconds)).
- **D subscribed to nothing**: D held no documents throughout. After B was killed, A's updates did not reach C within 15 seconds, while C's presence graph still listed A and D (with one connection for A). A device without subscriptions relays nothing.
- For a few seconds after B was killed, the number of peers in C's presence graph sometimes dropped: 1 where 2 were expected, and in one run, 0 peers 1 second after the kill. An offline indicator that follows the number of peers in the presence graph can therefore show offline for a moment when only one of two relays fails.

**Used in:** [Multi-hop relay](../../best-practices/sync-and-subscriptions.md#multi-hop-relay), [Key Characteristics](../understanding-ditto.md#key-characteristics).

### Each relay hop added about 2 to 5 ms

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs |
| Setup | Six peers in a line, all subscribed. The first peer updated a document ten times, and we took the median time until each peer's observer had the new value |

Median time until the observer had the new value:

| Peer | Two of the runs | The third run |
|---|---|---|
| The writer's own observer | 1.4 ms | 5.9 ms |
| 1 hop away | 3.3 to 3.7 ms | 10.8 ms |
| 2 hops | 5.4 to 5.5 ms | 14.7 ms |
| 3 hops | 7.3 ms | 17.9 ms |
| 4 hops | 9.0 to 9.1 ms | 20.6 ms |
| 5 hops | 10.7 to 10.8 ms | 23.2 ms |

- Each hop added about 2 ms in two runs and 3 to 5 ms in the third. The far end had every value within 25 ms.
- The peers ran on one Mac over TCP. On real devices, each hop adds its network round trip; the numbers show only that the hops themselves cost little.

**Used in:** [Multi-hop relay](../../best-practices/sync-and-subscriptions.md#multi-hop-relay).

### Devices that move between sites carry documents and deletions

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result. The large data set and short visit: three runs |
| Setup | Two hubs, A and B, that never connected to each other, both subscribed to the whole collection. One device moved between them by changing its `connect.tcpServers` from A to B and back, without stopping sync (see [TCP targets and listeners change while sync runs](connections-and-presence.md#tcp-targets-and-listeners-change-while-sync-runs)). A and B each wrote one order for site A and one for site B |

- **The carrying device subscribed to the whole collection**: after it had visited A, B received A's two orders within 3 seconds of the device moving to B, and the device received B's two. Back at A, A received B's two orders. A document deleted at A also disappeared from B on the device's next visit to B.
- **The carrying device subscribed only to `site = 'B'`**: only the documents for site B were carried. B did not receive the order for site A written at A, although hub B subscribed to the whole collection, and A did not receive the order for site A written at B, although it matched hub A's subscription too. Whether a document is carried depends on the subscription of the carrying device, not on that of the destination.
- The presence graph of the hub that the device was visiting did not list the other hub.
- **A large data set and a short visit**: to carry 20,000 documents of about 400 bytes written at A, the device first visited A for 1 second. None of the documents appeared on the device, and the following visit to B delivered nothing (an initial sync appears only when it completes; see [An initial sync appears on the receiving device all at once](#an-initial-sync-appears-on-the-receiving-device-all-at-once)). On its next visit to A, the device had all of them after 1.1 seconds, and on the visit to B after that, B had all of them after 1.5 to 1.7 seconds. The content was the same character repeated, which sync compresses (see [Sync traffic is compressed and carries field-level changes](#sync-traffic-is-compressed-and-carries-field-level-changes)), so real data takes longer.

**Not tested:** how long carrying the 20,000 documents takes without the short first visit. This test therefore cannot tell whether the part received during the 1-second visit was kept (that an interrupted initial sync resumes where it stopped is shown in [An initial sync stopped with sync.stop() resumes where it stopped](#an-initial-sync-stopped-with-syncstop-resumes-where-it-stopped)).

**Used in:** [Multi-hop relay](../../best-practices/sync-and-subscriptions.md#multi-hop-relay).

### A new, empty hub recovers the data from its clients

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | A hub and three clients, all subscribed to every document. Two clients wrote 500 documents each. The third received all of them and stopped sync, so that it held copies from before the deletion. One client deleted 50 documents with `DELETE`. The hub then closed, and 1 second later a new hub with an empty directory opened on the same port. Finally, the third client started sync again |

- The new hub held all 950 live documents about 4.1 seconds after it opened. Most of that time was the clients' `connect.retryInterval` of 5 seconds before they reconnected (see [A lost TCP connection is retried at the retry interval](connections-and-presence.md#a-lost-tcp-connection-is-retried-at-the-retry-interval)).
- The 50 deleted documents did not come back on the new hub either: the tombstones that the clients hold reach the new hub too.
- When the third client, stopped since before the deletion, came back, the 50 documents came back on no device, and they disappeared from the third client as well.
- Documents that only the old hub held, in a collection `hubNotes` that no client subscribed to, were not recovered, even when the new hub subscribed to that collection (0 documents in all three runs).
- After the tombstones have been reaped, deleted documents do come back, as [A device with an old copy resurrects a document after its tombstone is reaped](storage-and-deletion.md#a-device-with-an-old-copy-resurrects-a-document-after-its-tombstone-is-reaped) describes.

**Used in:** [Transport Configuration](../../best-practices/setup-and-lifecycle.md#transport-configuration).

## How an Initial Sync Arrives

### An initial sync appears on the receiving device all at once

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs |
| Setup | A hub held the documents. A new device subscribed to the collection, started sync, and counted the documents with `SELECT COUNT(*)` every 100 ms |

Time from the start of sync until all documents were visible:

| Documents | Size of each | Time |
|---|---|---|
| 1,000 | 500 bytes | 0.31 s |
| 5,000 | 500 bytes | 0.81 s |
| 20,000 | 500 bytes | 2.5 to 2.6 s |
| 1,000 | 10 KB (9.5 MiB in total) | 0.31 to 0.41 s |
| 100,000 | 500 bytes (48 MiB in total) | 12.3 to 16.3 s |

- At every size, the first document became visible at the same moment as the last one. With 20,000 documents, every check in the first 2.4 seconds or so returned 0, and the next one returned 20,000. With 100,000 documents, the count stayed at 0 for 12 to 16 seconds.
- Local reads did not wait meanwhile: `COUNT(*)` on the same collection and reads of another collection returned within 7 ms. The initial sync is applied in one step at the end.
- In this environment, the time depended on the number of documents; their size had little effect. 1,000 documents of 10 KB took hardly longer than 1,000 documents of 500 bytes.
- The transfer was 1.02 to 1.1 times the size of the content (random content, which does not compress).

**Not tested:** mobile devices and transports other than TCP, such as Bluetooth LE. The times there probably differ a lot, so do not use the numbers above as estimates.

**Used in:** [Subscription Lifecycle](../../best-practices/sync-and-subscriptions.md#subscription-lifecycle).

### An initial sync stopped with sync.stop() resumes where it stopped

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs |
| Setup | As in [An initial sync appears on the receiving device all at once](#an-initial-sync-appears-on-the-receiving-device-all-at-once), with 50,000 documents of 500 bytes, and a TCP relay between the two devices (see [How We Tested](how-we-tested.md#test-environment)) that counted the bytes. The receiving device interrupted the initial sync with `sync.stop()` and resumed it with `sync.start()` |

| Case | Result |
|---|---|
| No interruption | 6.2 to 8.4 seconds in total: at first, only 0.1 MiB flowed; then 26 MiB flowed within about a second, and the receiving device spent the rest applying them. The count stayed at 0 throughout and then jumped to 50,000 |
| Stopped before data flowed and resumed 1 second later | Done 2.7 to 4.5 seconds after resuming |
| Stopped after 15 to 18 MiB had arrived, then resumed | Only the remaining 8 to 11 MiB flowed after resuming, and the sync was done in 2.6 to 2.7 seconds. The data that had arrived was kept, although the count was still 0 when sync stopped |
| Stopped for 0.5 seconds every 3 seconds | Done in the second period |

**Not tested:** Bluetooth LE and other transports, and a connection that drops instead of `sync.stop()`.

**Used in:** [Subscription Lifecycle](../../best-practices/sync-and-subscriptions.md#subscription-lifecycle).

### A large initial sync holds up the device's other sync

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs with the peers in one process, and three more with each peer in its own process |
| Setup | A hub and a device. The device subscribed for the first time to 30,000 documents of 500 bytes each. 0.2 to 6 seconds later, the hub wrote one document to another collection, `alerts`, and the device wrote one to `orders`. In the second setup, each peer ran in its own process, a second client was connected to the hub, and both clients wrote every 100 ms |

- With one subscription, the initial sync took 2.0 to 2.5 seconds and appeared at once (see [An initial sync appears on the receiving device all at once](#an-initial-sync-appears-on-the-receiving-device-all-at-once)). The `alerts` documents that the hub wrote meanwhile arrived together, 0.5 to 0.6 seconds after the initial sync completed; the most delayed arrived about 2.4 seconds after it was written. Documents written after the initial sync arrived in 9 to 29 ms.
- The same happened when `alerts` had been subscribed and synced beforehand: changes for an existing subscription wait too.
- The device's writes did not reach the hub for up to 1.8 seconds during the initial sync. The device's own `INSERT` took up to 1.2 seconds, because it waits until a large incoming change has been applied (see [Large statements delay incoming changes and local writes](transaction-behavior.md#large-statements-delay-incoming-changes-and-local-writes)). The hub's `INSERT` took at most a few milliseconds: the hub's store was not held up.
- Splitting the 30,000 documents by `shard` into six subscriptions of 5,000 each did not help when the six were registered together: the other sync waited as it did with one subscription.
- Registering the six one at a time, each after the previous part had arrived, took about 5.0 to 5.1 seconds in total, about 2.5 times as long. In exchange, the `alerts` written meanwhile arrived within at most 1.4 seconds, the device's writes reached the hub within about 0.9 seconds, and the device's `INSERT` took at most 0.19 seconds.
- **Each peer in its own process**: the initial sync took 1.9 seconds. On the receiving device, the `alerts` that the hub wrote meanwhile arrived about 0.6 seconds after that; the largest delay was 2.2 to 2.3 seconds. The second client of the same hub received the same documents in 14 to 38 ms, and its own writes, each of which took about 1 ms, reached the hub within 36 ms. Only the receiving device's sync stops; the hub and the other devices keep syncing. The receiving device's writes took up to 1.3 to 1.4 seconds, and after that up to another 0.6 seconds to reach the hub. The results with the peers in one process therefore did not come from the peers competing for the CPU.
- We checked this over TCP on `127.0.0.1`. The size of the delays probably depends on the devices and on the speed of the connection.

**Not tested:** whether the receiving device's sync with peers other than the hub that it is directly connected to stops as well.

**Used in:** [Subscription Lifecycle](../../best-practices/sync-and-subscriptions.md#subscription-lifecycle), [Scope subscriptions to what the device needs](../../best-practices/sync-and-subscriptions.md#scope-subscriptions-to-what-the-device-needs).

## Subscription Priority



### Higher-priority subscriptions complete their first sync first

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same order |
| Setup | Two devices, each subscribed as described, connected through a TCP relay limited to 400 KB per second. The documents held 20 KB of random text each. The sender held four collections of 100 documents. The receiver registered one subscription per collection, the `Bulk` one first, then `Low`, `Normal`, and `High`; and, for comparison, the same four without a priority |
| Documentation | The 5.3.0 release notes: "Priority expresses preference, and does not guarantee delivery order." |

| Collection, by its priority | Complete after | The same collection without priorities |
|---|---|---|
| `High` | 5.1 to 10.1 s | 20.3 to 30.5 s |
| `Normal` | 10.2 to 15.2 s | 20.3 to 30.5 s |
| `Low` | 15.2 to 20.2 s | 20.3 to 30.5 s |
| `Bulk` | 20.3 to 25.3 s | 20.3 to 30.5 s |

- With priorities, the collections arrived one after the other in the order of their priority, although the lowest one had been registered first. They were about 5 seconds apart in every run, the time that one collection takes on this link.
- Without priorities, all four appeared at the same moment, at the end.

**Not tested:** Ditto Server; Bluetooth LE and other radio transports; a receiver with several senders; a sender on a release before 5.3.

**Used in:** [Subscription priority](../../best-practices/sync-and-subscriptions.md#subscription-priority).

### A change with High priority waits for a transfer that is already running

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | Two devices, each subscribed as described, connected through a TCP relay limited to 400 KB per second. The documents held 20 KB of random text each. The receiver subscribed to `orders`, then to a `catalog` of 400 documents (8 MB, about 20 seconds over this link). Two seconds into that first sync, the sender inserted one order. We compared `orders` and `catalog` both `Normal`, `orders` `High`, and `orders` `High` with `catalog` `Bulk` |
| Documentation | The 5.3.0 release notes: "Priority expresses preference, and does not guarantee delivery order." |

- The order arrived 18.3 to 18.5 seconds after it was written, together with the catalog, with every combination of priorities: the transfer that was already running finished first.
- Orders written after that arrived in 21 to 34 ms.

**Not tested:** several small subscriptions instead of one for the whole catalog; orders written before the catalog subscription was registered.

**Used in:** [Subscription priority](../../best-practices/sync-and-subscriptions.md#subscription-priority).

### Sustained High traffic stops a Bulk subscription

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | Two devices, each subscribed as described, connected through a TCP relay limited to 400 KB per second. The documents held 20 KB of random text each. The sender inserted a document into `load` about every 25 ms, about twice what the link carries. After 2 seconds, the receiver also subscribed to `rest`, which held 50 documents. After 20 more seconds, the writes stopped. `load` was `High` and `rest` `Bulk`, or both were `Normal` |
| Documentation | The 5.3.0 release notes: "Priority expresses preference, and does not guarantee delivery order." |

- With `High` and `Bulk`, no document of `rest` arrived during the 20 seconds. All 50 arrived 23.2 to 24.1 seconds after the writes had stopped, when the `High` backlog had been sent.
- With both `Normal`, all 50 had arrived after 10 seconds.

**Not tested:** the opt-in starvation relief (`sync_priority_starvation_*`, off by default).

**Used in:** [Subscription priority](../../best-practices/sync-and-subscriptions.md#subscription-priority).

### Different priorities show a transaction in parts

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs of five transactions each; every transaction gave the same result |
| Setup | Two devices, each subscribed as described, connected through a TCP relay limited to 400 KB per second. The documents held 20 KB of random text each. One transaction on the sender inserted 20 documents into `details` and one into `heads`. The receiver read both collections in one read-only transaction every 10 ms. `heads` was `High` and `details` `Bulk`, or both were `Normal` |

- With both `Normal`, the head and its 20 details appeared together, after 970 to 1,019 ms.
- With `High` and `Bulk`, the head appeared after 11 to 28 ms and the details after 988 to 1,013 ms: for about a second, the receiver showed a head without its details.

**Not tested:** two priorities within one collection.

**Used in:** [Transactions and Sync](../../best-practices/transactions.md#transactions-and-sync).

### Every SDK reports the priority of a subscription, normal by default

| | |
|---|---|
| Observed on | SDK 5.3.1: JavaScript, three runs; Swift on macOS, Flutter on macOS, and Kotlin on Android, one run each; every run gave the same result |
| Setup | One device registered subscriptions without a priority and with each of the four, and read `priority` of the handles and of the elements of `sync.subscriptions`. In JavaScript, also the same query twice with different priorities, a lower-case value, and the system collections on two connected devices |
| Documentation | The 5.3.0 release notes of each SDK add the option to `registerSubscription` and the `priority` of the subscription |

- Without the option, the priority was normal. Each handle, and each element of the list, reported the priority that it was registered with; two registrations of the same query kept one each.
- In JavaScript, `{ priority: 'high' }`, in lower case, threw `Expected 'options.priority' to be one of 'High', 'Normal', 'Low', or 'Bulk'`.
- `system:system_info` listed the priority in the `local_subscriptions[...]` rows, and `documents.per_priority_status` in `system:data_sync_info` had `synced_up_to_local_commit_id` and `last_update_received_time` for `high`, `normal`, `low`, `bulk`, and `system`, Ditto's own subscriptions.

**Not tested:** which priority two identical queries get; the documentation says the highest.

**Used in:** [Subscription priority](../../best-practices/sync-and-subscriptions.md#subscription-priority).

## Order and Atomicity of Incoming Changes

### Changes written in separate statements arrived in the order written

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs. Sustained writes: four runs |
| Setup | Two devices connected directly. The writer inserted 300 documents, each in its own statement, while the receiving device observed the collection; then the same while the receiving device was offline. The writer also inserted a parent and then a child, in separate statements, 30 times, and the receiving device observed a `LEFT OUTER JOIN` of the two. The setups of the other checks are described with their results below |

- With 300 documents in separate statements, the receiving device's observer was called 6 to 9 times. Every result held the first n documents; a state with a gap never appeared.
- 300 documents written while the receiving device was offline arrived after it reconnected, in 1 callback, also without a gap.
- With parents inserted before their children (30 pairs in separate statements), the receiving device's `LEFT OUTER JOIN` observer never showed a child without its parent.

**Orders and items in two collections.** The writer wrote 30 orders (`orders`), each with 20 items (`orderItems`), and the receiving device received the two collections through separate subscriptions, directly and through one relay device. Right after each callback of one collection's observer, the receiving device read the other collection and counted what was missing. Because the read comes after the callback, this can miss a gap, but it never counts a gap that did not exist.

| How the writer wrote | Orders without all their items | Items without their order |
|---|---|---|
| One transaction | Never (directly and through the relay device) | Never |
| Separate statements, orders first | Seen: 0 to 4 times directly and 3 to 9 times through the relay device, counted per callback | Never |
| Separate statements, items first | Never | Seen: 1 to 3 times |

- A transaction arrived whole across the two collections too.
- How often a gap shows depends on how the changes are grouped on arrival. Do not take the low counts as protection.
- Writing the items first and the order last kept "an order that is visible has all its items" in this test, for a receiving device that was connected, directly or through one relay device.
- Writing the items first worked only while every path to the receiving device carried both collections. With a faster relay that subscribed only to the orders, writing the items first failed in every run, and a backlog received after being offline appeared at once however it had been written (see [A fast relay with narrower subscriptions can show part of a transaction](#a-fast-relay-with-narrower-subscriptions-can-show-part-of-a-transaction)).

**Sustained writes.** The writer kept writing new documents at 100 to 10,000 a second (1, 50, or 100 per statement), and the receiving device queried every 50 ms. Up to 100,000 documents, at every rate, a document never appeared later than a document written after it (by `seq`) (see [One document per statement tops out at about 2,000 writes a second](performance-measurements.md#one-document-per-statement-tops-out-at-about-2000-writes-a-second)).

**Not tested:** whether writing the items first keeps orders complete when the receiving device registers the second subscription later; whether the order of arrival is guaranteed behavior; sustained writes through a relay, or received as a backlog after being offline.

**Used in:** [Transactions and Sync](../../best-practices/transactions.md#transactions-and-sync).

### Large transactions and statements arrived all at once

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs. Closing the receiving device during the transfer: SDK 5.1.0 and 5.2.0, one run each |
| Setup | A writer inserted 30,000 documents, and the receiving device observed `COUNT(*)` |

- With 30,000 documents in one transaction, the receiving device's `COUNT(*)` observer went from 0 to 30,000 in one step, after about 2.4 to 2.5 seconds. No intermediate count was visible.
- 30,000 documents in one `INSERT` statement, without a transaction, also appeared in one step, after about 2.1 to 2.2 seconds.
- 2,000 documents inserted one at a time, awaiting each, arrived in 3 to 8 steps within 2.3 to 3.3 seconds.
- Closing the receiving device during the transfer left no partial state. We closed it 0.3, 0.9, and 1.5 seconds after the write. At 0.3 seconds, nothing was kept (`close()` took 35 ms), and after the device reopened and synced, the 30,000 documents arrived at once after 1.8 seconds. At 0.9 and 1.5 seconds, the count before closing was 0, but `close()` took 0.2 to 0.8 seconds, and after reopening, the 30,000 documents were there. We think `close()` waited for the transaction that was being applied.

**Used in:** [Transactions and Sync](../../best-practices/transactions.md#transactions-and-sync).

### A fast relay with narrower subscriptions can show part of a transaction

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs of each case |
| Setup | Three devices, with each connection going through a TCP relay that counted the bytes and could limit the bandwidth (see [How We Tested](how-we-tested.md#test-environment)). The writer wrote 30 orders (`orders`), each together with its 20 items (`orderItems`), 30 ms apart, in one of three ways: one transaction, two statements with the order first, or two statements with the items first. The receiving device subscribed to both collections. It was connected to the writer directly over a link limited to 20 KB/s, and over a fast link to a relay device, which subscribed either to the orders only or to both collections. For comparison, all links were fast, or there was no relay device and only the slow link. Every 10 ms, the receiving device read the orders, the number of items of each order, and the orders again, counted the orders without all their items and the items without their order, and measured the time until everything was complete; because of the order of the reads, a state that did not exist is never counted. It also counted per observer callback and measured the bytes it received over each link |

Orders visible without all their items: how many, and for how long:

| Case (the receiving device's direct link to the writer) | One transaction | Orders first | Items first |
|---|---|---|---|
| Relay device subscribed to the orders only (slow direct link) | All 30 orders in 2 of 3 runs (median 0.39 seconds, at most 0.55 to 0.56 seconds); none in the other run | 3 to 30 (at most 0.58 seconds) | All 30 orders in every run (median 0.31 to 0.40 seconds, at most 0.47 to 0.57 seconds) |
| Relay device subscribed to both collections (slow direct link) | 0 | 1 to 16 (within 16 ms) | 0; 3 to 12 items without their order (within 27 ms) |
| Relay device subscribed to the orders only (fast direct link) | 0 | 12 to 15 (within 14 ms) | 0; 6 to 8 items without their order (within 28 ms) |
| No relay device (only the slow link) | 0 | 1 or 2 (within 33 ms) | 0; 3 to 7 items without their order (within 63 ms) |

- **It happens when the relay device delivers the orders first.** In the runs where it happened, the receiving device had received 4.1 to 4.3 KiB from the relay device, against 1.7 to 1.9 KiB in the other runs. We think the relay device delivered the orders first, and the items followed over the slow direct link. Why the relay device sent the orders in some runs and not in others was not examined.
- **It takes a partial path together with a slow complete path.** With a relay device that subscribed only to the orders, it did not happen when all links were fast. With the slow link alone, writing the items first never showed an order without its items (as in [Changes written in separate statements arrived in the order written](#changes-written-in-separate-statements-arrived-in-the-order-written)).
- **Writing the items first does not work in this layout.** It holds only when every path to the receiving device carries both collections.
- In every case, everything was complete in the end, after 0.95 to 1.3 seconds.
- **A backlog after being offline**: 300 orders and 6,000 items written while the receiving device was offline appeared at once, after 0.47 to 0.60 seconds, however they had been written, directly or through a relay device that subscribed to both collections. In none of the 54 cases was an order without its items or an item without its order visible: a backlog arrives as one step also when it was written without a transaction.
- **Items written by a second device**: a second device saw each order in its own observer and then wrote its 20 items, and the receiving device was connected only to the second device, or to the first device as well over the slow link. In none of the 18 cases did the items appear on the receiving device before their order. We think this is because the second device sends the order too (the receiving device received the bytes of the orders and of the items from the second device). 4 to 30 orders were visible before their items arrived (within 39 ms), which follows the order in which they were written.

**Not tested:** link speeds other than 20 KB/s; the writes were a little faster than that, so the delay built up slowly. Over a link as slow as Bluetooth LE, the time that orders are visible without their items is probably longer. Layouts other than a triangle. Orders and items kept in one document (the items in a map).

**Used in:** [Transactions and Sync](../../best-practices/transactions.md#transactions-and-sync).

## Sync Traffic and Convergence

### Sync traffic is compressed and carries field-level changes

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs |
| Setup | A TCP relay between the two devices (see [How We Tested](how-we-tested.md#test-environment)) counted the bytes that flowed in the 3 seconds before and after each operation, including TLS and the messages of the sync protocol itself |

| Operation | Transferred |
|---|---|
| Nothing, for 3 seconds | 0.1 KiB |
| First sync of 200 documents, each with a random string of 1 KB (195 KiB of content) | 205.8 KiB |
| A second registration of the same subscription | 0.1 KiB |
| Both registrations cancelled, 5 documents changed, the subscription registered again | 1.2 KiB |
| First sync of 200 documents, each with 1 KB of the same character repeated | 6.3 KiB |
| One field changed in a document of 50 fields of 1 KB random content (50 KB) with `UPDATE ... SET` | 1.3 KiB |
| The same with `DO UPDATE_LOCAL_DIFF` | 1.3 KiB |
| The same with a `DO UPDATE` of the whole document | 1.6 KiB |
| A `DO UPDATE` that changed nothing | 0.5 KiB |

- **Sync traffic is compressed.** Repeated characters made the first sync of 200 documents 6.3 KiB instead of 205.7 KiB, so content that compresses well transfers faster than its size suggests. In an earlier measurement with repeated content, a first sync of 200 KB came to 6.2 KiB: measuring transfer needs content that does not compress.
- A changed field travels as a field-level change however it was written; a `DO UPDATE` of the whole document cost little more than `UPDATE ... SET` (1.6 against 1.3 KiB).
- A `DO UPDATE` that changed nothing still produced sync traffic (0.5 KiB), which wakes an observer on the other device (see [Relay, rewrite, and subscription behavior of the guide held](#relay-rewrite-and-subscription-behavior-of-the-guide-held)).
- Registering the same subscription a second time transferred almost nothing, and registering it again after a cancel fetched only what had changed in between.

**Used in:** [What Syncs after Offline Edits](../crdt-types.md#what-syncs-after-offline-edits), [Subscription Lifecycle](../../best-practices/sync-and-subscriptions.md#subscription-lifecycle), [Document Size Limits](../../best-practices/data-modeling.md#document-size-limits).

### Only the current state syncs after offline edits

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs |
| Setup | A TCP relay between the two devices (see [How We Tested](how-we-tested.md#test-environment)) counted the bytes. The writer wrote while the receiving device had stopped sync with `sync.stop()`. We counted from the receiving device's `sync.start()` until it had caught up, and for 3 seconds after that |

| Written while the receiving device was offline | Transferred | Time until caught up |
|---|---|---|
| Nothing (reconnecting only) | 4.3 to 5.9 KiB | 51 to 52 ms |
| One `UPDATE` | 4.4 to 4.7 KiB | 52 to 53 ms |
| 1,000 `UPDATE`s of the same field | 3.8 to 4.6 KiB | 52 to 53 ms |
| A random string of 1 KB rewritten 1,000 times (1 MB written in total) | 5.1 to 5.4 KiB | 51 to 52 ms |
| 1,000 new documents of 100 bytes | 137.3 to 137.4 KiB | 106 to 108 ms |

- What syncs is the current state of each document, not the history of the writes: 1,000 updates of one field cost about as much as one. The intermediate values never reach other devices.

**Used in:** [What Syncs after Offline Edits](../crdt-types.md#what-syncs-after-offline-edits).

### In a full mesh, a new document arrives from nearly every neighbor

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs. Writes 45 seconds apart: SDK 5.2.0, one run |
| Setup | Six peers in one process, all subscribed to `SELECT * FROM notes`, each listening on its own port. Every connection went through a TCP relay that counted the bytes in both directions (see [How We Tested](how-we-tested.md#test-environment)), which gave the transfer of the whole mesh and what each peer received. Four layouts: a hub (5 connections), a line (5), a ring (6), and a full mesh (15). Every peer had the other five in `remotePeers`, and we measured only after each peer's direct connections matched the layout. The content was random strings of 1 KB, which hardly compress |

Transfer of the whole mesh, as a multiple of the bytes that the other five peers need to receive each document once. Even with each document delivered once, the protocol's overhead makes this about 1.16 to 1.24:

| Writes | Hub | Line | Ring | Full mesh |
|---|---|---|---|---|
| One peer writes 100 new documents, 20 ms apart | 1.24 | 1.24 | 1.47 to 1.66 | 4.95 to 5.28 |
| One peer writes 10 new documents, 1 second apart | 1.26 to 1.27 | 1.25 to 1.26 | 1.50 to 1.53 | 6.14 to 6.20 |
| One peer replaces one 1 KB value 20 times, 100 ms apart | 1.24 to 1.25 | 1.24 to 1.25 | 1.39 | 1.99 to 2.03 |
| Six peers each write 20 new documents at the same time | 1.16 to 1.18 | 1.16 to 1.21 | 1.38 to 1.40 | 4.29 to 4.84 |

- **In a full mesh, a document arrives from every neighbor.** With 10 documents written 1 second apart, every peer received 58 to 60 KiB (in the hub layout, 11 to 12 KiB): once from the writer and once from each of the other four, five times in all. With 100 documents written 20 ms apart, the peers received 410 to 526 KiB each (3.6 to 4.7 times the hub layout).
- **Spacing the writes out does not reduce it** (SDK 5.2.0). In a full mesh with one document written every 45 seconds, each peer received 4.5 to 5.5 KiB in 45 seconds without a write. In 45 seconds with one write, the peers that did not write received 10.5 to 14.5 KiB. The difference of about 6 to 7 KiB is about five copies. We think the duplicates come not from writes competing with each other but from each peer passing a document on to its neighbors right away, while it does not yet know that they have received it over another path. This test cannot tell whether a peer sends without checking or only learns too late.
- **In a ring, the peer farthest from the writer receives a document twice**, from both sides (213 to 215 KiB, against 121 KiB for most other peers). In two of the three runs, one of its neighbors also received some or all documents twice (169 and 215 KiB).
- **Updates of existing documents are duplicated less.** In a full mesh too, each peer received 37 to 38 KiB, about 1.7 times the 23 KiB of the hub layout.
- **Idle traffic is small in every layout**: 0.3 to 1 KiB in 5 seconds (1 KiB with the 15 connections of the full mesh).
- **Time until all peers agreed**: the 120 documents that six peers wrote at the same time took 0.43 to 0.49 seconds in the hub layout and in the line (about the time it took to write them), and 1.1 to 1.2 seconds in the ring and in the full mesh. All peers ran in one process and competed for the CPU, so the differences cannot be put down to the layout alone.

**Not tested:** more than six peers, and links other than TCP on one Mac, which have almost no latency. Over transports on which devices choose their connections themselves, such as Bluetooth LE, LAN, and AWDL, the number and shape of the connections differ (in a TCP mesh of seven or more devices, each device kept 3 to 9 direct connections; see [Devices in a full TCP mesh of seven or more keep 3 to 9 direct connections](connections-and-presence.md#devices-in-a-full-tcp-mesh-of-seven-or-more-keep-3-to-9-direct-connections)). Whether links with a high latency increase or reduce the duplicates. Sync through Ditto Server.

**Used in:** [Multi-hop relay](../../best-practices/sync-and-subscriptions.md#multi-hop-relay), [Key Characteristics](../understanding-ditto.md#key-characteristics).

### Convergence after simultaneous reconnects grew faster than the number of devices

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs, on one 14-core Mac running 6 to 21 processes |
| Setup | A hub and devices, each in its own process, started again for each case; the hub's TCP connection limit was 40. Each device stopped sync, confirmed that it was disconnected, and wrote orders with 200 bytes of random content, each in its own commit, incrementing a COUNTER in a shared document by 1 for each order. Then all devices started sync at the same time, or 0.5 seconds apart. The hub and the devices queried the number of orders and the COUNTER every 100 ms and recorded when they were complete |

In all 27 runs (9 cases × 3 runs), the hub ended with all documents, every device with all the documents it subscribed to, and all with a COUNTER that included every device's increments (at most 20 devices × 1,000 = 20,000). No COUNTER increment made offline was lost.

Times below are from the moment the first device started sync. Because they come from queries every 100 ms, they are accurate to about 0.1 seconds.

**All devices subscribed to all orders and started at the same time:**

| Devices × orders on each | The hub had all orders | All devices complete | A new document, written by the hub 1 second after the start, reached the devices |
|---|---|---|---|
| 5 × 200 | 0.1 s | 0.31 s | 0.02 to 0.03 s; written after the devices were complete |
| 10 × 200 | 0.2 to 0.3 s | 0.8 to 1.1 s | 0.02 to 0.16 s; written around the time they were complete |
| 20 × 200 | 0.5 to 0.9 s | 3.4 to 3.7 s | 1.2 to 2.6 s |
| 20 × 1,000 | 1.5 to 1.7 s | 15.9 to 17.1 s | 6.9 to 16.0 s |

- The hub received everything within about two seconds. The time goes into each device receiving all the other devices' orders: what leaves the hub is the number of devices × the number of other devices × the number of orders. From 5 to 10 devices (twice as many), the time about tripled, and with 20 devices (four times as many) it was 11 to 12 times as long. Because what leaves the hub grows with the square of the number of devices, we think the growth comes closer to the square with more devices.
- Once things had settled, a document written by the hub reached all devices within about 0.1 seconds (the query interval) in every case. A document written during the reconnection waits behind the changes that the devices had collected, as in [A large initial sync holds up the device's other sync](#a-large-initial-sync-holds-up-the-devices-other-sync).
- The hub's own `INSERT` waited for up to 0.26 seconds with 20,000 orders in total, and one device's `INSERT` for 0.11 seconds in one run (see [Large statements delay incoming changes and local writes](transaction-behavior.md#large-statements-delay-incoming-changes-and-local-writes)).
- With 20 devices, the hub (about 2 cores) and the devices (8 to 11 cores in total) used most of this Mac's CPU. On real devices, each device has its own CPU, so the times with 20 devices may be shorter there. The case with 5 devices used about 2 cores.

**Started 0.5 seconds apart** (20 × 200; the last device started 9.5 seconds after the first, and the new document was written after 5 seconds):

- All devices were complete after 10.0 to 10.1 seconds, later than with a simultaneous start (3.4 to 3.7 seconds). The last device was complete about 0.6 seconds after it started.
- Devices that were already syncing received the new document after a median of 0.04 to 0.06 seconds and at most 0.27 seconds. The devices that started later received it 0.3 to 0.6 seconds after they started.
- The hub used about 0.9 cores, less than half of what it used with a simultaneous start (about 2 cores). Because the staggered start took almost three times as long, the hub's total CPU time was about the same: staggering spreads the hub's work over time rather than reducing it.

**Narrower subscriptions on the devices** (20 × 1,000; the hub subscribed to everything):

| The devices subscribed to | COUNTER complete on all devices | The new document reached the devices | Hub CPU |
|---|---|---|---|
| All orders | 15.9 to 17.1 s | 6.9 to 16.0 s | About 2 cores |
| Their own orders only | 7.1 to 7.5 s | 1.8 to 6.2 s | 4.3 to 5.2 cores |
| No orders | 6.5 to 6.6 s | 2.4 to 5.6 s | 4.6 to 5.3 cores |

- With narrower subscriptions, the devices were complete in less than half the time, because they did not receive the other devices' orders. Subscribing to its own orders costs a device little more than subscribing to no orders at all.
- Still, after the hub had received everything (after 1.4 to 2.0 seconds), the COUNTER document, a single document, took about another 5 seconds to reach the last device.

**The same 20,000 orders from fewer devices** (the devices did not subscribe to orders): every device had the complete COUNTER after 2.2 to 2.5 seconds with 5 devices × 4,000 orders, 3.6 to 3.7 seconds with 10 × 2,000, and 6.5 to 6.6 seconds with 20 × 1,000. The time grows with the number of devices, not only with the number of orders. In this test, every connected device also sent orders, so the number of connected devices and the number of devices that sent cannot be told apart; [Hub CPU per change grows with the number of connected devices](performance-measurements.md#hub-cpu-per-change-grows-with-the-number-of-connected-devices) shows that a device that is only connected also raises the hub's CPU per change.

- The hub's memory (RSS at the end) grew with the number of devices for the same 20,000 orders: 237 to 245 MiB with 5 devices, 277 to 288 MiB with 10, and 350 to 397 MiB with 20 (490 to 576 MiB when the 20 devices received every order). Each device used 121 to 237 MiB (the most when it received every order).
- Once all devices were complete, the CPU of the hub and of the devices fell to nearly idle within 2 to 4 seconds. No long-running work followed.

**Used in:** [Scope subscriptions to what the device needs](../../best-practices/sync-and-subscriptions.md#scope-subscriptions-to-what-the-device-needs), [Starting and Stopping Sync](../../best-practices/setup-and-lifecycle.md#starting-and-stopping-sync).

## Stopping Sync and Closing Ditto

### Starting and stopping sync behaved as documented

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | Two connected devices. One of them called `sync.start()` while sync was running, then `sync.stop()`; both wrote while sync was stopped, the device registered a subscription, and then started sync again. A separate device called `sync.start()` without an offline license token |
| Documentation | Ditto's [Syncing Data documentation](https://docs.ditto.live/sdk/latest/sync/syncing-data#stopping-sync) says that stopping sync disconnects the device from every peer and pauses all active subscriptions |

- A second `start()` while sync was running did nothing.
- Right after `stop()`, `isActive` was `false`, and the device disappeared from the other device's presence graph within 22 to 23 ms.
- The subscriptions stayed registered, and the documents that both sides wrote while sync was stopped were exchanged after `start()`. A subscription registered while sync was stopped took effect after `start()`.
- `start()` without an offline license token threw an error whose message begins with `Sync could not be started because Ditto has not yet been activated. This can be achieved with a successful call to setOfflineOnlyLicenseToken`.

**Used in:** [Starting and Stopping Sync](../../best-practices/setup-and-lifecycle.md#starting-and-stopping-sync), [Sync stop, close, and inspection](../../best-practices/sync-and-subscriptions.md#sync-stop-close-and-inspection).

### A write made right before close or stop may not leave the device

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs of three trials each (nine trials per case) |
| Setup | A hub and a device, each in its own process. The device subscribed only to its own documents, connected to the hub, and 0.5 seconds later wrote one document with random content (so that the compression of sync traffic does not shrink it): 100 bytes, 1 MB, or 300 KB through a TCP relay limited to 100 KB per second (see [How We Tested](how-we-tested.md#test-environment)). It then ended in one of the ways in the table. We checked whether the hub received the document within 3 seconds (10 seconds over the slow link). If it did not, the device opened the same directory again, connected directly to the hub (also in the trials over the slow link), and we measured the time until the document arrived |

"Right after the `await`" was, in our test, about 1 ms after the write completed: the test sent its reply and ended on the next timer. An app that runs `await execute(); await ditto.close();` leaves less time than that, so the counts below are upper bounds. Where the count was 0, a shorter gap does not change it.

Trials (of 9) in which the hub received the document:

| How the device ended | 100 B | 1 MB | 300 KB over the slow link |
|---|---|---|---|
| Stayed open | 9 | 9 | 9 (after about 3.0 seconds) |
| `close()` after waiting for the confirmation | 9 | 9 | 9 |
| `close()` right after the `await` | 6 | 0 | 0 |
| `close()` without awaiting the write | 0 | 0 | not tested |
| `sync.stop()` right after the `await` | 3 | 0 | 0 |
| Process exit without `close()`, right after the `await` | 7 | 0 | not tested |
| SIGKILL right after the `await` (a crash, or the operating system ending the app) | 4 | 0 | not tested |
| SIGKILL 20 ms or 200 ms later (over the slow link: 1 second later) | 9 | 9 | 0 (1 second later) |

- The hub received the document 5 to 19 ms after the write started for 100 bytes, 21 to 45 ms for 1 MB, and 2.97 to 3.0 seconds for 300 KB over the slow link. When the write's `await` completed (after 1 to 12 ms for 100 bytes, and usually after 11 to 22 ms for 1 MB), the document had often not been sent yet.
- `synced_up_to_local_commit_id` reached the write's `commitID` at about the same moment as the hub received the document (we checked both every 5 ms; the difference was −2 to +14 ms). Closing after waiting for it delivered every write, at every size and over the slow link (27 of 27). `close()` and `sync.stop()` do not wait for changes that are being sent.
- When `close()` was called without awaiting the write, the JavaScript `close()` waited for the write to complete (see [In JavaScript, close() completes pending writes](javascript-sdk.md#in-javascript-close-completes-pending-writes)), but the write was not sent (0 of 18).
- A write that did not arrive was still in the device's store in every case. After the device opened the same directory again, the write reached the hub in 111 to 153 ms (over the direct connection; over the slow link it would take about 3 seconds again). If the device never syncs again, because it broke or its directory was deleted (see [Deleting the directory after close() leaves no data behind](persistence-directory.md#deleting-the-directory-after-close-leaves-no-data-behind)), the change never reaches other devices.
- 100 bytes arrived in 20 of the 36 trials that ended right after the `await`: a small write often gets out in time, but an app cannot rely on it.

**Not tested:** logging out. The `cleanup` callback of `logout()` runs after sync has stopped (see [Authentication](../../best-practices/setup-and-lifecycle.md#authentication)), so for the same reason it could remove changes that have not been sent yet. `logout()` cannot be used in our small-peers-only setup, so we could not check this.

**Used in:** [Resource Cleanup and Shutdown](../../best-practices/setup-and-lifecycle.md#resource-cleanup-and-shutdown), [Monitoring Sync Status](../../best-practices/sync-and-subscriptions.md#monitoring-sync-status).

### A change written right after another device stops sync did not reach it

| | |
|---|---|
| Observed on | SDK 5.3.1: with the two devices connected directly, three runs, and through a relay, three runs; 20 rounds per delay in every run |
| Setup | A device X called `sync.stop()`, and we checked `presence.graph.remotePeers` on X every 5 ms. As soon as it was empty, or 100, 250, 500, or 1,000 ms later, a writer updated a small document that both devices subscribed to. We read X's copy 2 seconds after the write, then started sync on X again and waited until it had the update before the next round. The writer was connected to X directly, or both were connected only to a relay (a TCP hub) |

- The update did not reach X in any round, over the direct connection or through the relay, at every delay.
- X's presence graph was empty 0 to 14 ms after `sync.stop()`.
- The other side can notice later. When the writer wrote at once, the writer's presence graph still listed X in 0 to 2 of the 20 rounds of a run. From 100 ms on, it did not. The update did not reach X in those rounds either.
- After X started sync again, it received the update in every round.

**Not tested:** a write made before X's own presence graph was empty (the first 0 to 14 ms); `close()` instead of `sync.stop()`; transports other than TCP between processes on one machine; large documents; the Flutter SDK.

**Used in:** none yet.

## Inspecting Subscriptions

## How Quickly Sync Status Changes

### The sync session status lags about 73 seconds behind a peer that stops sync or closes

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs each of `sync.stop()` and `close()`; every run gave the same result |
| Setup | Two connected devices that subscribed to the same collection. One of them called `sync.stop()`, or, in a separate test, closed Ditto with `close()`. We measured how long the other device's `system:data_sync_info` row for it kept `sync_session_status` at `Connected`, read every 500 ms, and when its presence graph dropped the device |

- After `sync.stop()`, `sync_session_status` stopped being `Connected` 72.9 to 73.1 seconds later. The presence graph dropped the device after about 0.1 seconds.
- After `close()`, it stopped being `Connected` 72.8 to 73.0 seconds after `close()` was called. `close()` returned after 33 to 38 ms, and the presence graph had dropped the device by then. The row stayed, with `Not Connected`.
- The constant value looks like a fixed timeout.

**Not tested:** a device that stops responding without closing its connection (its presence is described in [A silent network outage removes a peer after about 7 seconds](connections-and-presence.md#a-silent-network-outage-removes-a-peer-after-about-7-seconds)); more than two devices.

**Used in:** [Monitoring Sync Status](../../best-practices/sync-and-subscriptions.md#monitoring-sync-status).

### An empty commit is confirmed only with the next sync exchange

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs each of the `commitID` of statements that changed nothing and of the confirmation |
| Setup | (1) One device without sync ran three statements that changed nothing: an `UPDATE` whose `WHERE` matched nothing, and `INSERT ... ON ID CONFLICT DO NOTHING` and `ON ID CONFLICT DO UPDATE_LOCAL_DIFF` with an existing document, unchanged. (2) Two connected devices that subscribed to one collection and had synced one document; 3 seconds after they agreed, one of them ran an `UPDATE` whose `WHERE` matched nothing. When that `commitID` had been confirmed, it ran an `UPDATE` that changed the document. For each `commitID`, we measured how long it took to be reflected in `synced_up_to_local_commit_id` of the device's `system:data_sync_info` row for the other device, read every 250 ms |

- Each of the three statements that changed nothing returned a `commitID`, with an empty `mutatedDocumentIDs()`.
- **A statement that changed nothing**: its `commitID` appeared in `synced_up_to_local_commit_id` 1.5 to 27.2 seconds later.
- **A statement that changed a document**: its `commitID` appeared after 0.25 to 0.27 seconds.
- An empty commit is not confirmed on its own but with the next sync exchange between the two devices. How long that takes depends on when the exchange happens: about 27 seconds in two runs and 1.5 seconds in the third.
- The 27 seconds match the periodic update that an observer of `system:data_sync_info` showed with an idle peer ([An observer of system:data_sync_info was called 4 times in 40 seconds with an idle peer](observer-behavior.md#an-observer-of-systemdata_sync_info-was-called-4-times-in-40-seconds-with-an-idle-peer)); we think empty commits are confirmed with that update.

**Not tested:** whether a later commit that changes a document confirms an earlier empty commit at once; more than two devices.

**Used in:** [Monitoring Sync Status](../../best-practices/sync-and-subscriptions.md#monitoring-sync-status).
