# Documents and Limits

What happens at the edges of a document: a merge that pushes a document over the hard size limit, also between SDK releases, how heavy a document becomes when many devices have written it or one device has updated it many times, and how deep a document can nest. What many top-level fields or many collections cost is measured in [Many Fields and Many Collections](performance-measurements.md#many-fields-and-many-collections) on Performance Measurements. How the tests were run, and what they did not cover, is described in [How We Tested](how-we-tested.md). The rules that follow from these observations are in [Document Size Limits](../../best-practices/data-modeling.md#document-size-limits) and [Flat or nested](../../best-practices/data-modeling.md#flat-or-nested).

**In brief**

- When two devices together push a document over the hard size limit, each device drops the other's change and keeps its own version ([An oversized merge leaves devices with different versions](#an-oversized-merge-leaves-devices-with-different-versions)).
- Updates of such a document stop in both directions until one device evicts it, and that device loses its own changes to the document ([An oversized document stops syncing until one side evicts it](#an-oversized-document-stops-syncing-until-one-side-evicts-it)).
- A write that makes a document larger than the hard limit fails with an error and changes nothing ([A write over the hard size limit fails](#a-write-over-the-hard-size-limit-fails)).
- A document grows with the number of devices that ever wrote it, also when they all wrote the same field and only one value remains: with 300 writers, the first sync was about 11 times and each later change 6 to 13 times as heavy. One device updating a document 10,000 times did not make it heavier ([A document grows with the number of devices that wrote it](#a-document-grows-with-the-number-of-devices-that-wrote-it), [Repeated updates do not grow a document](#repeated-updates-do-not-grow-a-document)).
- An argument can nest 125 levels and a literal 97 levels, while `UPDATE` paths can build much deeper documents ([Nesting depth is limited differently for arguments, literals, and paths](#nesting-depth-is-limited-differently-for-arguments-literals-and-paths)).
- Updating a document 1,000 levels deep ended the writing peer's process during sync ([Very deep documents end a peer's process during sync](#very-deep-documents-end-a-peers-process-during-sync)).

## The Hard Size Limit across Devices

### An oversized merge leaves devices with different versions

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | Two devices, A and B, held the same document (`big` in the collection `blobs`), with the default hard limit of 5,242,880 bytes. While disconnected, A added a 3 MiB field `partA` and B a 3 MiB field `partB`. Then they reconnected, and we waited 20 seconds |
| Documentation | The SDK 5.2.0 release notes say that a device drops a replication diff that would push a document over the hard size limit, and lists the document in `system:sync_degradations` |

- After sync, A held only `partA`, and B only `partB`; the two versions stayed different. A later `UPDATE` of the document succeeded on A.
- `system:sync_degradations` on each device had one row: `{"collection": "blobs", "document_id": "big", "reason": "documentTooBig", "senderPeerKey": "<the other device's peer key>"}`. No API reported an error or a warning.
- What happens to later updates, and to an eviction, is described in [An oversized document stops syncing until one side evicts it](#an-oversized-document-stops-syncing-until-one-side-evicts-it).
- A device on SDK 5.3.1 and one on 5.2.0 behaved the same: each kept its own part and listed the document (three runs). A device on 5.1.0 stores the combined document and can no longer update it (see [Mixed Releases](../upgrading.md#mixed-releases)).

**Used in:** [What Concurrent Edits Produce](../crdt-types.md#what-concurrent-edits-produce), [System Virtual Collections](../system-reference.md#system-virtual-collections).

### An oversized document stops syncing until one side evicts it

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | Two devices A and B made the document diverge as in [An oversized merge leaves devices with different versions](#an-oversized-merge-leaves-devices-with-different-versions). Then A wrote a small field `noteA` and B a small field `noteB` (`'b1'`) on that document, and another document was added. Finally, B evicted the document with `EVICT` and wrote `noteB` again (`'b2'`) |
| Documentation | According to the SDK 5.2.0 release notes, the document then receives no more updates on that device until it is evicted and synced again |

- On the diverged document, even small updates reached neither device, in either direction: A had only `noteA`, and B only `noteB`. The other document synced normally.
- After B evicted the document, B received A's version (`partA` and `noteA`) within 15 seconds. B's `partB` and `noteB: 'b1'` remained nowhere: they were lost. `noteB: 'b2'`, which B wrote afterwards, reached A, and the two devices held the same document.
- A's `system:sync_degradations` kept its `documentTooBig` row; B's row disappeared with the eviction.
- Recovering with `EVICT` therefore loses the evicting device's changes to the document that had not synced, and keeps the version of the device that did not evict.

**Used in:** [Document Size Limits](../../best-practices/data-modeling.md#document-size-limits).

### A write over the hard size limit fails

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device without sync. A document with a 3 MiB field, then an `UPDATE` that adds a second 3 MiB field, and an `INSERT` of a new 6 MiB document; then the stored document was read |

- The `UPDATE` failed with `Update failed: <store> Document _id = "big" size is 6291697 bytes and exceeds limit of 5242880 bytes`, and the `INSERT` with the same message for the new document. The stored document kept only its first field.

**Used in:** [Document Size Limits](../../best-practices/data-modeling.md#document-size-limits).

## Document Weight and the Number of Writers

### A document grows with the number of devices that wrote it

| | |
|---|---|
| Observed on | SDK 5.3.1, one run |
| Setup | 300 new devices, one at a time, connected to a hub, received the document, wrote it, confirmed that the write had reached the hub, and closed. Then a new client, connected through a relay that counted the bytes, subscribed to one document at a time, and we counted the bytes that crossed the relay for the first sync and for one change made on the hub. The bytes are counted in both directions, after TLS and compression, and include the registration of the subscription |

Bytes for the first sync and for one change made on the hub:

| Document | First sync | One change on the hub |
|---|---|---|
| One field that only the hub wrote, 300 times | 599 | 300 |
| A document that the hub created after the writers had left, and wrote 300 times | 692 | 302 |
| One field `x`, written by 30 devices | 1,195 | 625 |
| One field `x`, written by 100 devices | 2,612 | 1,645 |
| One field `x`, written by 300 devices | 6,929 | 3,167 |
| A `COUNTER` that only the hub incremented, 30 or 1,000 times | 631 and 544 | 267 and 331 |
| A `COUNTER` that 30 devices incremented by 1 each | 1,155 | 734 |
| A `COUNTER` that 100 devices incremented by 1 each | 2,875 | 979 |
| A `COUNTER` that 300 devices incremented by 1 each | 9,499 | 2,762 |
| 100 fields, each written by a different device | 3,737 | 1,114 |
| 100 fields, all written by the hub | 3,038 | 276 |

- A document grows roughly in proportion to the number of devices that wrote it, both for the first sync and for each later change. With 300 writers of the same field, the first sync was about 12 times and one change about 11 times as heavy as for a field that only the hub wrote as often.
- Only the last device's value remained in `x`, yet each device that had written it added about 21 bytes to the first sync and about 10 bytes to each change. For a `COUNTER`, each device added about 30 bytes and 8 bytes. A `COUNTER` that only the hub incremented did not grow with the number of increments.
- A document that the hub created and wrote after the writers had left cost as little as the hub's other documents: the weight is in the document itself, not in the state of the hub.
- Overwriting the value does not bring the weight back down. After the hub had written the documents once more (no writer's value remained), a second new client received the field written by 300 devices with 8,121 bytes, the `COUNTER` incremented by 300 devices with 7,239 bytes, and the hub-only documents with about 600 bytes.
- Times did not differ. The first sync took about 70 ms for every document, and a change about 30 ms.
- One result is unexplained: a `COUNTER` that only the hub incremented 300 times, alternating with writes to two other documents, came to 1,399 bytes, more than the counters incremented 30 or 1,000 times in a row.
- A device whose whole persistence directory was deleted comes back with a new peer key (see [Deleting only ditto_store keeps the peer key and leaves some writes unsynced](persistence-directory.md#deleting-only-ditto_store-keeps-the-peer-key-and-leaves-some-writes-unsynced)), so a reinstalled device writes as a new device and adds to the weight.
- If the growth stays proportional beyond 300 devices, a document that 3,000 devices wrote would cost about 60 KB on the first sync and about 30 KB per change. This is a calculation, not a measurement.

**Not tested:** what the added bytes contain (for example, a list of the devices that wrote the document); sizes on disk or in memory (the numbers are bytes on the wire after compression); more than 300 devices; whether the weight goes down after about 7 days, when Ditto removes the information about peers that have not connected (see [Eviction frequency](../../best-practices/deletion-and-storage.md#eviction-frequency)), since we measured only within minutes of the writes; the traffic of one document per device instead of one shared document.

**Used in:** [Document Size Limits](../../best-practices/data-modeling.md#document-size-limits), [When counters are appropriate](../../best-practices/data-modeling.md#when-counters-are-appropriate).

### Repeated updates do not grow a document

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs |
| Setup | One device updated a document holding 1 KB of random data 10,000 times with `UPDATE`, awaiting one statement at a time, and incremented a COUNTER 10,000 times. We compared these documents with a document of the same size written once: a new device subscribed to each document in turn through the relay that counts bytes |

- **Document size**: a new device received 1.4 KiB for the document written once, 1.3 KiB for the document updated 10,000 times, and 1.3 KiB for the document whose COUNTER was incremented 10,000 times. The history of updates does not stay in the document and does not add to what is sent.
- **Write time**: 10,000 `UPDATE` statements and 10,000 increments each took 3.1 to 3.8 seconds.

**Used in:** none yet.

## Nesting Depth

### Nesting depth is limited differently for arguments, literals, and paths

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result. The exact limits, found by a binary search: SDK 5.1.0 and 5.2.0, one run each, with the same results at every depth that we also tried on 5.3.1 |
| Setup | A document of maps nested N levels below its root (`{n: {n: ... {leaf: 1}}}`, with N keys `n`) was passed as a query argument, written as a literal in a DQL statement, or built with an `UPDATE ... SET n.n.(…).leaf = 1` path. |

| How the document is written | Deepest that worked | One level deeper |
|---|---|---|
| A document passed as an argument | 125 levels of maps below the root | 126 levels: `Invalid query arguments: recursion limit exceeded at offset ...` |
| An object or array literal in a DQL statement | 97 levels | 98 levels: `DQL parser error: Unexpected token {` |
| An `UPDATE ... SET n.n.(…).leaf = 1` path | Not limited in the same way: a path 5,000 levels deep was accepted, and a document 1,000 levels deep could be built (reading it took a few milliseconds) | An `UPDATE` that made the document 1,500 levels deep ended the process (`SIGILL`, no message) |

- The argument limit applies to the depth of the whole argument, also to arguments that are not documents (`SELECT :x`).
- The literal limit is of the same kind as the limit on nested parentheses (see [Conditions fail at 48 to 98 levels of nesting](dql-behavior.md#conditions-fail-at-48-to-98-levels-of-nesting)).
- A document deeper than 125 levels cannot be written back as it was read with `INSERT ... ON ID CONFLICT DO UPDATE`, because of the argument limit.
- `SHOW ALL` lists no system parameter for the nesting depth.

**Used in:** [Flat or nested](../../best-practices/data-modeling.md#flat-or-nested), [Merge Semantics in Detail](../crdt-types.md#merge-semantics-in-detail).

### Very deep documents end a peer's process during sync

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | Two peers on the same release, each in its own process. After the writing peer had synced a shallow document, the document was made N levels deep with `UPDATE` paths and synced; only paths can build a document deeper than the argument limit (see [Nesting depth is limited differently for arguments, literals, and paths](#nesting-depth-is-limited-differently-for-arguments-literals-and-paths)). After 5 seconds, we checked whether both processes were still running, reopened the receiving peer, and read the depth that had arrived. When the receiving peer had ended, we opened it without sync, evicted the document, and synced again |

- A document 300 levels deep synced.
- With 1,000 levels, **the writing peer's process ended** (`SIGILL`, no message) when it sent the change, and again each time it started sync. The receiving peer kept running, and kept the earlier, shallow version.
- Without a peer, the same device can build and read a 1,000-level document (see [Nesting depth is limited differently for arguments, literals, and paths](#nesting-depth-is-limited-differently-for-arguments-literals-and-paths)), so sending the change is what fails.
- Devices on earlier releases fail elsewhere: with 5.2.0 on both sides, the receiving peer's process ended at 800 and 1,000 levels, and on 5.0.3, every query on a collection that holds a document 30 or more levels deep ends the process, also when the document arrived from a device on 5.3.1 (see [Mixed Releases](../upgrading.md#mixed-releases)).

**Not tested:** depths between 300 and 1,000 levels on 5.3.1.

**Used in:** [Flat or nested](../../best-practices/data-modeling.md#flat-or-nested), [Mixed Releases](../upgrading.md#mixed-releases).
