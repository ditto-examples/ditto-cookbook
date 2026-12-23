# Attachment Behavior

How attachments behaved: which devices can deliver a blob, what a fetch reports and how it continues after an interruption, how a transfer affects document sync on a slow link, and when Ditto collects blobs that no document references. How the tests were run, and what they did not cover, is described in [How We Tested](how-we-tested.md). The two parts of an attachment, the token and the blob, are described in [Attachment Architecture](../../best-practices/attachments.md#attachment-architecture). The rules that follow from these observations are in [Fetching Attachments](../../best-practices/attachments.md#fetching-attachments), [Attachments Are Immutable](../../best-practices/attachments.md#attachments-are-immutable), [Availability](../../best-practices/attachments.md#availability), and [Size Guidance](../../best-practices/attachments.md#size-guidance).

**In brief**

- A blob travels only from a device that holds it: with three devices in a line, the device at the end could fetch a blob only after the device in the middle had fetched it ([Attachments relay only through devices that fetched them](#attachments-relay-only-through-devices-that-fetched-them)).
- A fetch interrupted by `sync.stop()` stays pending and continues where it stopped after `sync.start()`; a device that already holds the same bytes downloads nothing, because identical content gets the same attachment ID ([An interrupted fetch resumes, and identical content is not downloaded again](#an-interrupted-fetch-resumes-and-identical-content-is-not-downloaded-again)).
- A fast fetch can complete with a single `Completed` event and no `Progress` event, and `system:data_sync_info` does not show it; 60 fetches started at once all completed ([Fast fetches can complete without progress events](#fast-fetches-can-complete-without-progress-events)).
- On a slow link, documents sent in the same direction as a large attachment wait behind the attachment data already queued: at 1 MB/s, 1.3 to 1.7 seconds at the median and up to 3.1 seconds, and documents in the other direction waited as well ([A large attachment holds up documents on a slow link](#a-large-attachment-holds-up-documents-on-a-slow-link)).
- Unreferenced blobs are collected about 10 minutes later while Ditto stays open, but only after a JavaScript app has let go of its attachment objects for them (the values that `newAttachment` and `fetchAttachment` return), and at once when the store is opened again. Attachments with the same bytes share one blob ([Unreferenced blobs are collected after about 10 minutes](#unreferenced-blobs-are-collected-after-about-10-minutes)).
- A fetch ends at once on a device that never received the referencing document by sync, also while the holder is connected, and on a device that deleted the document and opened its store again. On a device that received the document, a fetch that no connected peer can serve stays pending without an event, also after the document was deleted there, and a device that deleted the document but has not collected the blob still serves it. The terminal `Deleted` status that the release notes describe appeared only in those cases ([A fetch waits while no device holds the blob, and a device that deleted the document still serves it](#a-fetch-waits-while-no-device-holds-the-blob-and-a-device-that-deleted-the-document-still-serves-it), [A fetch of a collected blob stays pending instead of ending with Deleted](#a-fetch-of-a-collected-blob-stays-pending-instead-of-ending-with-deleted)).

## Relaying and Fetching Attachments

### Attachments relay only through devices that fetched them

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | Three devices in a line, A–B–C, each subscribed to the documents; only A held the blob, and C fetched it |

- **Relay**: while only A held the blob, C's fetch made no progress for 15 seconds. Once B had fetched the blob (9 to 17 ms), C's fetch also completed at once.

**Used in:** [Attachment Architecture](../../best-practices/attachments.md#attachment-architecture), [Availability](../../best-practices/attachments.md#availability).

### A fetch waits while no device holds the blob, and a device that deleted the document still serves it

| | |
|---|---|
| Observed on | SDK 5.3.1: procedures (1) and (2), three runs each; procedure (3), three runs. Every run gave the same result |
| Setup | (1) Two devices; the second received two documents with attachments by sync, and the only device that held the blobs was disconnected. The second device started a fetch and then deleted that document locally while the fetch waited; it deleted the other document first and then fetched with the token it had read from it. Each fetch was watched for 20 seconds. (2) The device that held the blob deleted the document; then another device, which still had the token, started a fetch and reconnected. (3) The JavaScript SDK, one holder and two fetching devices: tokens of documents that the fetching device had received by sync, with the document still there, deleted or evicted locally, or deleted and the store closed and opened again; and tokens of documents in a collection that the fetching device did not subscribe to, which the app passed to it inside the process. Each with the holder connected or after it had stopped sync, watched for 10 seconds |
| Documentation | The 5.2.0 release notes (DS-842): "Requesting an attachment that no document references anymore now delivers a terminal `Deleted` status" |

- **No peer can deliver the blob** (procedure 1): while the only peer that held the blob was disconnected, the fetch stayed pending for 20 seconds without an event, both when the fetching device deleted the document during the fetch and when it started the fetch after it had deleted the document. In both cases, the token had arrived with the document by sync.
- **Whether a fetch waits or ends at once** (procedure 3) depended on whether the fetching device had received the document that references the attachment, not on the connection to the holder:

| Fetching device | Holder connected | Holder stopped sync |
|---|---|---|
| Received the document by sync, and it is still there | Completed within 11 ms | Pending for 10 seconds, no event |
| Received the document, then deleted or evicted it locally | Not tested | Pending for 10 seconds, no event |
| Received the document, deleted it, and opened its store again | Not tested | Ended at once (within 2 ms) |
| Never received the document; the app passed the token to it | Ended at once (within 2 ms) | Ended at once |

How the JavaScript SDK reports a fetch that ends at once (a `Deleted` event, then `store/attachment-not-found`) is in [In JavaScript, fetchAttachment fails at once for a token that the store did not receive by sync](javascript-sdk.md#in-javascript-fetchattachment-fails-at-once-for-a-token-that-the-store-did-not-receive-by-sync). The Kotlin SDK failed at once with `Attachment not found` for a token from another store that it had never connected to (see [In Kotlin, fetchAttachment waits without progress while no peer delivers the blob](kotlin-sdk.md#in-kotlin-fetchattachment-waits-without-progress-while-no-peer-delivers-the-blob)).
- **The holder deleted the document**: after the peer that held the blob had deleted the document, another device started a fetch and reconnected, and the fetch **completed** (2.0 seconds) instead of ending with `Deleted`. Deleting the document does not remove the blob from the device that holds it at once.
- **The documented `Deleted` status appeared only in part**: in procedures (1) and (2), and in [A fetch of a collected blob stays pending instead of ending with Deleted](#a-fetch-of-a-collected-blob-stays-pending-instead-of-ending-with-deleted), in which the holder had collected the blob, the fetch did not end. In procedure (3), a fetch that the device started after it had deleted the document and opened its store again ended at once. A fetch that was already pending when the document was deleted, and one started before the store was opened again, kept waiting.

**Not tested:** in procedure (3), a deletion that the fetching device received by sync before it opened its store again, and an evicted document followed by opening the store again; procedure (3) with the other SDKs.

**Used in:** [Fetching Attachments](../../best-practices/attachments.md#fetching-attachments), [Attachments Are Immutable](../../best-practices/attachments.md#attachments-are-immutable), [Availability](../../best-practices/attachments.md#availability).

### An interrupted fetch resumes, and identical content is not downloaded again

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs |
| Setup | Two devices with the relay between them, counting the bytes. Attachments of 20 MB and 5 MB with random content. (1) The receiving device called `sync.stop()` in the middle of fetching the 20 MB attachment, and later `sync.start()`. (2) The receiving device created an attachment with `newAttachment` from the same bytes as the other device's 5 MB attachment, then fetched the other device's attachment |

- When the receiving device called `sync.stop()` after 10.3 to 11.6 MiB had passed the relay, the fetch did not fail and stayed pending (one progress event arrived while sync was stopped). It completed 79 to 152 ms after `sync.start()`, and only 7.7 to 9.0 MiB flowed after sync resumed: the data that had arrived was kept.
- The attachment that the receiving device created from the same bytes got the same ID as the other device's attachment. The fetch of the other device's attachment then completed with 0 MiB transferred.

**Used in:** [Fetching Attachments](../../best-practices/attachments.md#fetching-attachments), [Availability](../../best-practices/attachments.md#availability), [Attachment Architecture](../../best-practices/attachments.md#attachment-architecture).

### Fast fetches can complete without progress events

| | |
|---|---|
| Observed on | SDK 5.3.1: the 20 MB fetch, three runs; the fetches started at once, three runs |
| Setup | Fetches between two devices. During a 20 MB fetch, we watched the rows of `system:data_sync_info` and the fetch events. Then several fetches started at once: 60 attachments of 200 KB (compared with fetching 20 of them one after another) |

- The 20 MB fetch completed in less than 1 second. During it, the rows of `system:data_sync_info` did not change once. The fetch delivered a single event, `Completed`, and no `Progress` event.
- 60 fetches of 200 KB started at once all completed, in 0.43 to 0.44 seconds, about 7 ms per attachment, the same as when each fetch was awaited before the next.
- The checks of starting and stopping sync that ran together with these are described in [Starting and stopping sync behaved as documented](subscriptions-and-replication.md#starting-and-stopping-sync-behaved-as-documented).

**Used in:** [Fetching Attachments](../../best-practices/attachments.md#fetching-attachments), [Size Guidance](../../best-practices/attachments.md#size-guidance).

## Attachments on Slow Links

### A large attachment holds up documents on a slow link

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs. The number of TCP connections: SDK 5.2.0, one run |
| Setup | A hub and a client with the relay between them, limiting the bandwidth in each direction; the relay added no latency. Apart from the relay's own buffer, about 1 MB more queued in the operating system's socket buffers between the sender and the relay (see [Slow links keep the connection and the presence entry](connections-and-presence.md#slow-links-keep-the-connection-and-the-presence-entry)). The hub and the client each wrote one small document every 250 ms, and we compared the time until it reached the other side before, during, and after a fetch |

Time until a small document reached the other side (median / maximum):

| Case | Same direction as the transfer | Opposite direction |
|---|---|---|
| Before and after the transfer | 17 to 29 ms / 27 to 42 ms | 17 to 29 ms / 27 to 42 ms |
| The client fetches a 50 MB attachment from the hub at 10 MB/s (about 5.0 s) | 0.22 to 0.23 s / 0.25 s | 19 to 21 ms, as before the transfer |
| The client fetches a 5 MB attachment from the hub at 1 MB/s (about 5.0 s) | 1.3 to 1.7 s / 2.0 to 3.1 s | 0.44 to 0.52 s / 1.1 to 1.8 s |
| The hub fetches a 5 MB attachment from the client at 1 MB/s (a photo being sent) | 1.3 to 1.6 s / 2.2 to 3.0 s | 0.42 to 0.50 s / 1.0 to 1.8 s |
| For comparison: an initial sync of 10,000 documents (about 5.3 MB) at 1 MB/s (5.9 to 6.5 s) | 3.4 to 4.1 s / 6.2 to 6.9 s | 0.52 to 0.65 s / 1.1 to 2.1 s |

- During a transfer, documents still arrived before it ended: the longest delay was shorter than the transfer. The median delay was roughly inversely proportional to the bandwidth. Documents in the opposite direction were delayed as well at 1 MB/s. The direction of the fetch did not change the pattern.
- Counted from the fetch's progress (`downloadedBytes` of `Progress`), at 1 MB/s, 1.3 to 1.9 MB (median) and 2.1 to 3.2 MB (maximum) of the attachment were queued ahead of a document in the same direction, and the document waited behind them. Most of this was probably in the operating system's socket buffers.
- An initial sync of documents held up documents in the same direction until it had finished, longer than the attachment did (see [A large initial sync holds up the device's other sync](subscriptions-and-replication.md#a-large-initial-sync-holds-up-the-devices-other-sync)).
- The hub and the client had one TCP connection between them, before and during the fetch: attachments and documents travel over the same connection.

**Not tested:** Bluetooth LE, which is slower still, and real Wi-Fi with its latency and buffers; the relay ran over TCP on `127.0.0.1` and limited only the bandwidth.

**Used in:** [Size Guidance](../../best-practices/attachments.md#size-guidance).

## Garbage Collection of Blobs

### Unreferenced blobs are collected after about 10 minutes

| | |
|---|---|
| Observed on | SDK 5.3.1: opening the store again, three runs; every other case, one run. The 60-minute run, attachments never put in a document, and received blobs whose object was held or dropped: SDK 5.1.0 and 5.2.0, one or two runs each |
| Setup | A device replaced two attachments and deleted one document that had an attachment, which left five blob files, two of them referenced. We counted the blob files while Ditto stayed open, after `close()`, and after opening the same directory again. In another case, the app either kept the objects that `newAttachment` and `fetchAttachment` returned, or dropped them and called the JavaScript garbage collector (`gc()`) every minute, for 12 minutes. We also watched `fs_usage_attachment` in `system:system_info` after a 2 MB attachment had been replaced and a document with a 1 MB attachment deleted, and attached files with the same bytes to two documents |

- **Collection after about 10 minutes**: when the app had dropped the returned objects and JavaScript garbage collection ran, unreferenced blobs were collected in the 10th minute while Ditto stayed open; the blob that a document still referenced remained, also in a run of 60 minutes. This matches `attachments_gc_interval_secs` (600) in `SHOW ALL`. `fs_usage_attachment` fell from 5.67 MB to 2.73 MB after 610 seconds: the two unreferenced blobs, 3 MB together, were collected. The value is updated about every 10 seconds.
- **Held objects keep their blobs**: when the app kept the object that `newAttachment` returned, the unreferenced blob was not collected in 12 minutes.
- **Attachments never put in a document**: an attachment that `newAttachment` created but that was never written to a document was collected in the 10th minute once its object was dropped and garbage collection ran. If the app fails before it writes the attachment to a document, the blob does not stay on disk for good.
- **Blobs received from another device**: the same applies. While the receiving device kept the object that `fetchAttachment` returned, the blob stayed for 12 minutes after the sending device had deleted the document; after the object was dropped and garbage collection ran, the blob was collected in the 10th minute.
- **Opening the store again collects them at once**: five blob files were still there after 20 seconds with Ditto open and right after `close()`, and opening the same directory again left two within 5 seconds. The new process has no attachment objects left. A device that had received the blobs behaved the same: three files before, and one after.
- **A shorter interval**: with `ATTACHMENTS_GC_INTERVAL_SECS` set to 15 seconds and `ATTACHMENTS_RETAINED_CLAIM_IDLE_SECS` to 5, or with these two and `ATTACHMENTS_QUEUE_CLEANUP_INTERVAL_SECS` and `ATTACHMENTS_CLAIM_REAP_INTERVAL_SECS` at 5 to 10 seconds, the unreferenced blobs were collected at the first check, after 15 and 10 seconds.
- **Identical content**: attachments with the same bytes get the same ID, and only one copy is stored on disk. Attaching a file with the same content to another document does not add a blob.

**Not tested:** the Flutter SDK, and whether Dart attachment objects keep their blobs in the same way.

**Used in:** [Attachments Are Immutable](../../best-practices/attachments.md#attachments-are-immutable).

### A fetch of a collected blob stays pending instead of ending with Deleted

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | Device A was the only device that held the blob, and device B had received only the token. B disconnected; A deleted the document, then closed and opened again, which removed A's blob file (from one file to none; see [Unreferenced blobs are collected after about 10 minutes](#unreferenced-blobs-are-collected-after-about-10-minutes)). B started a fetch and then reconnected |
| Documentation | The 5.2.0 release notes (DS-842): "Requesting an attachment that no document references anymore now delivers a terminal `Deleted` status" |

- B received the deletion, and its copy of the document was gone, but the fetch stayed pending for 30 seconds, and no event arrived.
- B had not opened its store again. With the procedures in [A fetch waits while no device holds the blob, and a device that deleted the document still serves it](#a-fetch-waits-while-no-device-holds-the-blob-and-a-device-that-deleted-the-document-still-serves-it), a fetch ended at once in the way that the release notes describe only when the fetching device had deleted the document and opened its store again.

**Used in:** [Fetching Attachments](../../best-practices/attachments.md#fetching-attachments).
