# Storage and Deletion

What happens to data that is removed: how a deletion flag, `DELETE`, and `EVICT` reach other devices, when tombstones are reaped and what a device with an old copy does after that, what removed data costs in documents and sync traffic, and how much of it stays on disk. What deleted, evicted, and flagged documents cost in queries is measured in [Queries and Indexes](performance-measurements.md#queries-and-indexes) on Performance Measurements. How the tests were run, and what they did not cover, is described in [How We Tested](how-we-tested.md). The rules that follow from these observations are in [DELETE and Tombstones](../../best-practices/deletion-and-storage.md#delete-and-tombstones), [Soft Delete](../../best-practices/deletion-and-storage.md#soft-delete), [EVICT](../../best-practices/deletion-and-storage.md#evict), [Choosing DELETE, Soft Delete, or EVICT](../../best-practices/deletion-and-storage.md#choosing-delete-soft-delete-or-evict), [Monitoring Storage](../../best-practices/deletion-and-storage.md#monitoring-storage), and [Data at Rest](../../best-practices/security.md#data-at-rest).

**In brief**

- Husk documents, soft delete with a subscription that excludes flagged documents, eviction, tombstones, and `INITIAL DOCUMENTS` behaved as the guide describes ([Soft delete, husk, eviction, and tombstone behavior of the guide held](#soft-delete-husk-eviction-and-tombstone-behavior-of-the-guide-held)).
- Once a device has reaped an expired tombstone, a device that missed the deletion brings the old document back to every device, without an error or a warning. The TTL counts from the tombstone's HLC timestamp, so a deleting device whose clock runs ahead delays reaping ([A device with an old copy resurrects a document after its tombstone is reaped](#a-device-with-an-old-copy-resurrects-a-document-after-its-tombstone-is-reaped)).
- On a new store, reaping first runs at a random time within 10 minutes of starting, drawn again at every start, so apps that run for short periods reap rarely. With a preferred hour, a device reaps only if it runs during that hour of its local time ([Reaping at a preferred hour runs at startup or a whole number of hours later, within that hour](#reaping-at-a-preferred-hour-runs-at-startup-or-a-whole-number-of-hours-later-within-that-hour)).
- A deletion flag sends about 28 bytes per document and `DELETE` about 43 bytes. Evicting documents that a subscription still matches downloads all of them again within seconds ([Deletion flags and DELETE transfer little, and eviction under a subscription refetches](#deletion-flags-and-delete-transfer-little-and-eviction-under-a-subscription-refetches)).
- `EVICT` makes a device forget what it knew: a relay that evicts flagged documents receives the old, unflagged versions back from devices that missed the flag, and a document inserted with an evicted ID merges with the old version that other devices hold ([A relay that evicts flagged documents receives old versions back from devices that missed the flag](#a-relay-that-evicts-flagged-documents-receives-old-versions-back-from-devices-that-missed-the-flag), [Inserting with an evicted document's ID merges with the old version](#inserting-with-an-evicted-documents-id-merges-with-the-old-version)).
- Every different map key removed with `UNSET` adds about 54 bytes to a new device's first sync, and reaping does not remove these records; adding and removing the same key again and again adds almost nothing ([Removed map keys keep adding to a new device's first sync](#removed-map-keys-keep-adding-to-a-new-devices-first-sync)).
- 10,000 updates grew the write-ahead log of the document store to between 100 and 240 MB, and closing Ditto removed it. The on-disk logs kept the lines of about 100,000 writes. `system:system_info` keeps old rows of each storage value, so read the newest row by `timestamp` ([The write-ahead log can grow to over 200 MB](#the-write-ahead-log-can-grow-to-over-200-mb), [The on-disk logs kept about 100,000 writes](#the-on-disk-logs-kept-about-100000-writes), [system:system_info keeps old rows of each storage value](#systemsystem_info-keeps-old-rows-of-each-storage-value)).
- Removing data does not shrink the files at once, and most removed values can still be read from them after Ditto closes. By default, Ditto reclaims free space only above 100 MB ([Evicting data does not free disk space at once](#evicting-data-does-not-free-disk-space-at-once), [Most deleted and evicted values remain in the database files](#most-deleted-and-evicted-values-remain-in-the-database-files)).

## Deletion across Devices

### Soft delete, husk, eviction, and tombstone behavior of the guide held

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | Five checks: a husk document and its cleanup; a device whose subscription excludes soft-deleted documents; eviction with and without a matching subscription, followed by an insert with the evicted ID; a deletion and a device that never had the document; `INITIAL DOCUMENTS` seeds for an ID that another device deleted |

| What we checked | Result | Described in |
|---|---|---|
| Husk documents | `COUNT(*)` counted the husks (2). `WHERE year >= 2000` and `WHERE make IS NOT MISSING AND make IS NOT NULL` excluded them; `make IS NOT NULL` alone kept them. Running the `DELETE` again removed the husk from the other device within 0.25 seconds. | [Husk documents](../../best-practices/deletion-and-storage.md#husk-documents) |
| A subscription that excludes soft-deleted documents, on a device that already held the document | All five cases behaved as described: the flag arrived; edits made while the document was flagged did not arrive; a restore arrived together with those edits; the cleanup `DELETE` did not arrive; a flag set while the device was offline also arrived | [Soft delete, subscriptions, and cleanup](../../best-practices/deletion-and-storage.md#soft-delete-subscriptions-and-cleanup) |
| `EVICT` | A document evicted while a subscription still matched it came back in about 0.26 seconds. A document evicted after the subscription was cancelled had not come back after 10 seconds. Inserting `{c: 1}` with the evicted `_id` merged on the other device into `{a: 1, b: 1, c: 1}`. The inserting device held only its own `{c: 1}` while it did not subscribe, and received the merged document when it subscribed | [EVICT](../../best-practices/deletion-and-storage.md#evict) |
| Tombstones and a device that never had the document | A device B that was offline during the deletion connected with a device N that had never seen the document: N received the old version. When N then connected with device A, which had deleted it, the document disappeared from N and B | [DELETE and Tombstones](../../best-practices/deletion-and-storage.md#delete-and-tombstones) |
| `INITIAL DOCUMENTS` | A seed that another device had deleted stayed deleted when it was seeded again with the same content. With different content, it became `{"theme": null}` on every device. A new device that seeded different content before its first connection also turned it into `null` on every device | [Default Data with INITIAL Documents](../../best-practices/data-modeling.md#default-data-with-initial-documents) |

**Used in:** [Husk documents](../../best-practices/deletion-and-storage.md#husk-documents), [Soft delete, subscriptions, and cleanup](../../best-practices/deletion-and-storage.md#soft-delete-subscriptions-and-cleanup), [EVICT](../../best-practices/deletion-and-storage.md#evict), [DELETE and Tombstones](../../best-practices/deletion-and-storage.md#delete-and-tombstones), [Default Data with INITIAL Documents](../../best-practices/data-modeling.md#default-data-with-initial-documents).

## Tombstones and Reaping

### A device with an old copy resurrects a document after its tombstone is reaped

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result. The time of the reaper's first run was checked by hand in seven runs on SDK 5.2.0 |
| Setup | A hub H, a deleting device D, and an owner C held a document `z`. C closed; D deleted `z`, the deletion reached H, and D closed. H was reopened with its clock 26 hours ahead (see [How We Tested](how-we-tested.md#test-environment)) and `REAPER_TIMING_RANDOM_VARIATION_SECONDS` set to 0, and C was also reopened 26 hours ahead and connected to H. The cases differ in `TOMBSTONE_TTL_HOURS` and in D's clock |

| TTL | D's clock | Tombstone reaped on H | `z` on H after C came back |
|---|---|---|---|
| 168 hours (default) | Correct | No | Stayed deleted (and C's `z` was deleted too) |
| 1 hour | Correct | Yes | Came back (C's old version) |
| 30 hours | Correct | No | Stayed deleted |
| 30 hours | 10 hours behind; D had created `z` | Yes | Came back |
| 30 hours | 10 hours behind; D had received `z` from H | No | Stayed deleted |
| 1 hour | 30 hours ahead; D had created `z` | No | Stayed deleted |

- Zombie data occurs. When a device that was offline during the deletion comes back to a device that has reaped the expired tombstone, the deleted document returns to every device in its old version, without an error or a warning. The reaping shows in the log line `Evicted ~1 tombstones from t due to expired TTL` at level INFO (`t` was the collection).
- The TTL counts from Ditto's timestamp on the tombstone (its HLC timestamp). The HLC follows the deleting device's clock, so the TTL is roughly measured from that clock. If the deleting device has received changes first, however, its HLC has already moved forward to their time, and its slow clock no longer matters (see [A device whose clock runs ahead wins concurrent edits made within the clock difference](clocks-and-time.md#a-device-whose-clock-runs-ahead-wins-concurrent-edits-made-within-the-clock-difference)).
- A deletion by a device whose clock runs behind expires earlier: with a 30-hour TTL, the tombstone from a device 10 hours behind was reaped after 26 hours. A deletion by a device whose clock runs ahead is reaped later by the size of the offset: with a 1-hour TTL, the tombstone from a device 30 hours ahead was still there after 26 hours.
- **When the reaper runs**: on a new store, the first run happens at a random time within `REAPER_TIMING_RANDOM_VARIATION_SECONDS` (600 by default) after startup: after 59, 89, 253, and 471 seconds, and not within 90 seconds in three more runs (seven runs). With the parameter set to 0, it ran 0.35 seconds after startup. On a reopened store, it runs at startup if `DAYS_BETWEEN_REAPING` (1 day) has passed since the previous run by the device clock, and not otherwise: reopened 2 hours later, it did not run; 26 hours later, it did. The time of the previous run is kept in the store.
- The random delay is drawn again at every start. With the default settings, six starts of 8 seconds each, with the clock moved 11 minutes ahead between them, never reaped. Opening once more with the delay set to 0 then reaped at startup (SDK 5.1.0 and 5.2.0, one run each by hand). An app that is used again and again for less than 10 minutes therefore reaps only by chance, at some of its starts.

**Used in:** [Tombstone TTL and reaping](../../best-practices/deletion-and-storage.md#tombstone-ttl-and-reaping), [Choosing DELETE, Soft Delete, or EVICT](../../best-practices/deletion-and-storage.md#choosing-delete-soft-delete-or-evict).

### Reaping at a preferred hour runs at startup or a whole number of hours later, within that hour

| | |
|---|---|
| Observed on | SDK 5.2.0 and 5.1.0, one run of each procedure below. Altogether, local time was confirmed in three runs, reaping at startup in two, and the hourly check in four. `DittoConfig.systemParameters`: one more run on 5.2.0 |
| Setup | A peer reopened a store on which reaping had already run, with its device clock about 26 hours ahead, so that `DAYS_BETWEEN_REAPING` had passed. `REAPER_TIMING_RANDOM_VARIATION_SECONDS` was 0. `ENABLE_REAPER_PREFERRED_HOUR_SCHEDULING` and `REAPER_PREFERRED_HOUR` (an hour from 0 to 23, 0 by default) were passed as environment variables. The procedures varied the time of reopening, by the device clock in Japan Standard Time (JST, UTC+9), and the preferred hour |

| Procedure | Reopened at (JST) | `REAPER_PREFERRED_HOUR` | Watched for | Runs |
|---|---|---|---|---|
| Local time or UTC | 12:59:40 | 13 (13:00 local time) and 4 (the same hour in UTC) | 62 minutes | 5.2.0, one run |
| Hourly check | 14:30 and 14:10 | 15 and 14 | 62 minutes | 5.2.0, one run |
| At startup | 15:10 | 14, 15, and 16 | 90 seconds | 5.2.0 and 5.1.0, one run each |
| Two hours later | 15:30 (5.2.0) and 17:30 (5.1.0) | 17 (5.2.0) and 19 (5.1.0) | 130 minutes | 5.2.0 and 5.1.0, one run each |

- `REAPER_PREFERRED_HOUR` is an hour of the device's local time, not of UTC. In the first procedure, only 13 reaped; 4 did not reap in 62 minutes. At startup, too, the peer with 15 reaped at 15:10 JST.
- When the local hour at reopening matched the setting, the peer reaped at startup: 14 at 14:10 and 15 at 15:10, 0.3 seconds after opening, on 5.2.0 and 5.1.0 alike. Otherwise it did not reap at startup: 14 and 16 at 15:10 did not reap in 90 seconds.
- A peer that had not reaped at startup reaped exactly a whole number of hours after startup, when the local hour matched. None of them reaped at the start of the hour (13:00, 15:00, 17:00):

  | Reopened at (JST) | Preferred hour | Reaped |
  |---|---|---|
  | 12:59:40 | 13 | At 13:59:40, 3,600 seconds after startup |
  | 14:30 | 15 | At 15:30:00, 3,600 seconds after startup |
  | 15:30 (5.2.0) | 17 | Not at 16:30; at 17:30:00, 7,200 seconds after startup |
  | 17:30 (5.1.0) | 19 | At 19:30:00, 7,200 seconds after startup |

  At an hourly point where the hour does not match, nothing appears in the log. That the device checks every hour is therefore our inference from reaping at exactly +3,600 and +7,200 seconds.
- As a result, a device that runs through the whole preferred hour reaps at some point within it. A device that does not run during that hour, or that closes within the hour before its check comes, does not reap. A point-of-sale app that is closed at night and keeps the default hour 0, for example, would never remove its tombstones.
- Values passed as environment variables (`DITTO_ENABLE_REAPER_PREFERRED_HOUR_SCHEDULING`, `DITTO_REAPER_PREFERRED_HOUR`) appear in the INFO log at startup as `system parameter default overridden` (see [DITTO_ environment variables set system parameters at startup](configuration-and-diagnostics.md#ditto_-environment-variables-set-system-parameters-at-startup)). They took effect on 5.1.0 as well.
- On 5.2.0, passing the parameters in `DittoConfig.systemParameters` gave the same result (one run): reopened at 19:10 by the device clock, the peer with 19 reaped after 0.29 seconds, and those with 18 and 20 did not reap in 90 seconds.

**Used in:** [Tombstone TTL and reaping](../../best-practices/deletion-and-storage.md#tombstone-ttl-and-reaping).

## Deletion Traffic and Eviction

### Deletion flags and DELETE transfer little, and eviction under a subscription refetches

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs. The eviction warning: SDK 5.2.0, one run |
| Setup | Two devices held 5,000 documents with 500 bytes of random content each, and the relay between them counted the bytes (see [How We Tested](how-we-tested.md#test-environment)). The writing device removed documents in three ways. We measured the time until the other device reflected each change, and the bytes that flowed |

| Removal on the writing device | Until the other device reflected it | Bytes sent | Per document |
|---|---|---|---|
| `UPDATE ... SET isDeleted = true` on 2,500 documents | About 240 ms | About 70 KiB | About 28 bytes |
| `DELETE` of 2,500 documents | About 250 to 315 ms | About 106 KiB | About 43 bytes |
| `EVICT` of the remaining 2,500 documents, with the subscription to the whole collection kept | The local documents were gone in 19 to 27 ms, and all 2,500 were received again within 3 seconds | About 1.35 MiB | — |

- `DELETE` does not send the content (about 1.2 MiB). A deletion flag and `DELETE` both send little; `DELETE` sends about 1.5 times as much.
- The eviction did not change the other device's documents; the evicting device simply downloaded everything it had evicted again.
- **Eviction warning**: Ditto writes a warning when post-eviction session cleanup runs too frequently (see [Eviction frequency](../../best-practices/deletion-and-storage.md#eviction-frequency)). It did not appear in this pattern: on two connected devices, 40 evictions of one document each, 0.5 seconds apart, produced no WARN line about eviction, cleanup, or sessions in the log at level Info.

**Not tested:** the frequency and the time window that trigger the eviction warning.

**Used in:** [EVICT](../../best-practices/deletion-and-storage.md#evict), [Eviction frequency](../../best-practices/deletion-and-storage.md#eviction-frequency), [Choosing DELETE, Soft Delete, or EVICT](../../best-practices/deletion-and-storage.md#choosing-delete-soft-delete-or-evict), [Cancelling subscriptions and local data](../../best-practices/sync-and-subscriptions.md#cancelling-subscriptions-and-local-data).

### A relay that evicts flagged documents receives old versions back from devices that missed the flag

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | A writer W and a device X connected through a relay R that subscribed to active documents only. While X was disconnected, W set the deletion flag on a document; R received the flag and then evicted the flagged document with `EVICT FROM orders WHERE isDeleted = true`. Then W disconnected and X connected |

- X did not receive the flag and kept the document as `isDeleted: false`.
- **R received the old, active version (`isDeleted: false`) back from X within 1 second.** R had seen the flagged version, but forgot it by evicting it, and from then on held the old version as an active document, which it can show as active and pass on to other devices.
- When R widened its subscription to the whole collection and W connected, the flag reached X within 3 ms.

**Used in:** [Soft delete, subscriptions, and cleanup](../../best-practices/deletion-and-storage.md#soft-delete-subscriptions-and-cleanup), [Flag-based eviction](../../best-practices/deletion-and-storage.md#flag-based-eviction).

### Inserting with an evicted document's ID merges with the old version

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | A hub and a device held `{a: 1, b: 1, items: {k1: 1}}`. The device cancelled its subscription (otherwise it receives the document again at once; see [Deletion flags and DELETE transfer little, and eviction under a subscription refetches](#deletion-flags-and-delete-transfer-little-and-eviction-under-a-subscription-refetches)), evicted the document, and inserted `{a: 2, items: {k2: 2}}` with the same ID. Then it subscribed again, and we waited until both devices held the same document |

- The `INSERT` after `EVICT` succeeded without an ID conflict, and the device showed only the new version, `{a: 2, items: {k2: 2}}`.
- After the device subscribed again, both devices held `{a: 2, b: 1, items: {k1: 1, k2: 2}}`. `a`, which the new version wrote, took the new value; `b` and `items.k1`, which the new version did not have, came back from the old version. `EVICT` is not a deletion, so an insert with the same ID merges with the version that other devices still hold.

**Not tested:** a `DELETE` before inserting again. How a deletion merges with a later insert of the same ID is a row of the table in [The merge table of the guide held](merge-behavior.md#the-merge-table-of-the-guide-held).

**Used in:** [EVICT](../../best-practices/deletion-and-storage.md#evict).

### Removed map keys keep adding to a new device's first sync

| | |
|---|---|
| Observed on | SDK 5.3.1: the table, three runs; reaping and the comparison with one document per entry, three runs each |
| Setup | (1) A hub kept a map with 10 entries and repeatedly added a UUID key and removed it with `UNSET`. A new peer subscribed to that document only, through the relay that counts bytes, and we measured what it received in its first sync. (2) On a hub with `TOMBSTONE_TTL_HOURS` set to 1, we added and removed 1,000 keys, deleted another document with `DELETE`, and reopened the hub with its clock 26 hours ahead (see [How We Tested](how-we-tested.md#test-environment)), so that the reaper ran at startup |

What a new peer received in its first sync:

| History of the map (10 entries remain) | First sync | Time to write the history |
|---|---|---|
| No history | 4.8 KiB | — |
| 100 keys added and removed | 11.4 to 11.5 KiB | 0.09 to 0.10 s |
| 1,000 keys added and removed | 60.3 to 60.5 KiB | 1.2 to 1.7 s |
| 5,000 keys added and removed | 270.2 to 270.6 KiB | 15.4 to 16.4 s |
| The same key added and removed 1,000 times | 5.9 to 6.1 KiB | 0.7 s |
| 1,000 keys, then the whole map assigned again | 60.7 to 61.2 KiB | — |
| 1,000 keys, then the whole map removed with `UNSET` and assigned again | 6.2 to 6.4 KiB | — |

- The first sync grew by about 54 bytes per removed key (a 36-character UUID; bytes counted at the relay, so after compression and including TLS). Adding and removing the same key again and again added almost nothing: the growth follows the number of different keys removed. (Disk usage is in the comparison below.) Extrapolated from the results up to 5,000 keys, 10,000 removed keys would add about 0.5 MB.
- Assigning the whole map again did not reduce it, because assigning an object merges with it. Removing the whole map with `UNSET` and then assigning it brought the first sync almost back to that of a map without history. That removal has a side effect: an entry that an offline device added before the `UNSET` (by timestamp) stays as a key whose value is `null` (see [A key added concurrently survives a later removal as null](merge-behavior.md#a-key-added-concurrently-survives-a-later-removal-as-null)).
- Writes slowed down as removed keys accumulated: about 0.6 to 0.9 ms per statement up to 1,000 keys, and about 1.6 ms on average up to 5,000. Reads (`SELECT *`) took 0.1 to 0.3 ms and hardly changed.
- Reaping did not remove the records. After the hub reopened 26 hours ahead, the tombstone of the deleted document was reaped (`Evicted ~1 tombstones from carts due to expired TTL`), but the map's first sync went from 59.2 to 59.6 KiB before reopening to 64.8 to 65.0 KiB after it. It did not shrink and grew by the 100 keys added and removed in between.

**One document per entry**: we kept the same list as one document per entry and compared. With 10 entries kept and 1,000 added and removed, a new peer's first sync was 59.4 to 59.5 KiB with one map (`UNSET`), and 5.3 KiB with one document per entry (`DELETE`).

- A new peer hardly receives anything for the deletion of documents it never held. (We did not measure 10 documents without deletions, but the result is about the same as the map without history, 4.8 KiB.)
- A peer that already held the entries receives every removal in both shapes (`DELETE` costs about 43 bytes per document, from the 2,500 documents and about 106 KiB in [Deletion flags and DELETE transfer little, and eviction under a subscription refetches](#deletion-flags-and-delete-transfer-little-and-eviction-under-a-subscription-refetches)). The shapes differ in a new peer's first sync and in whether reaping removes the records: after the hub reopened 26 hours ahead, the reaper removed the 1,000 documents' tombstones (`Evicted ~1000 tombstones from tickets`), while the map did not change.
- On disk, the writing hub's `ditto_store` was 80 to 206 MB right after the writes, mostly the write-ahead log, so the two shapes could not be compared then. After reopening and closing, it was 357 to 425 KiB for the map and 1,067 to 1,095 KiB for the documents per entry; we think this is because freed space is not returned even after reaping (see [Evicting data does not free disk space at once](#evicting-data-does-not-free-disk-space-at-once)).

**Not tested:** a collection of 10 documents without deletions, for comparison with the documents per entry.

**Used in:** [Adding, updating, and removing map entries](../../best-practices/data-modeling.md#adding-updating-and-removing-map-entries).

## Disk Space and the Write-Ahead Log

### Evicting data does not free disk space at once

| | |
|---|---|
| Observed on | SDK 5.3.1, one run; SDK 5.2.0 gave the same pattern in four runs. `DELETE` instead of `EVICT`, and an earlier start and shorter interval with the default threshold: SDK 5.2.0, one run each |
| Setup | We inserted about 60 MB (3,000 documents with random content), evicted all of them, and measured the size of the persistence directory 12 and 42 seconds after `EVICT`, after closing, and 15 seconds after reopening. We also measured with the incremental vacuum's start delay set to 0 seconds, its interval to 5 seconds, and its threshold to 1 MB or 30 MB, passed in `DittoConfig.systemParameters` |

- With the default settings, the directory did not shrink up to 42 seconds after `EVICT` (84 MB → 86 MB). Closing folded the write-ahead log (WAL) into the database file, leaving 65 MB, and after reopening it stayed at 67 MB. The evicted data remains as free space inside the SQLite files.
- **The defaults** (from `SHOW ALL`): the automatic reclaim starts 300 seconds plus a random delay of up to 1,200 seconds after startup (5 to 25 minutes), runs every 3,600 seconds, and reclaims only when the free space exceeds `BACKEND_SQLITE3_INCREMENTAL_VACUUM_THRESHOLD_BYTES` (104,857,600, that is, 100 MB). After the `EVICT`, the debug log showed 15,044 free pages (`reclaimable_bytes=61620224`, about 62 MB). With only the start and the interval brought forward and the threshold left at 100 MB, this free space was not reclaimed (one run).
- With the threshold at 1 MB, the directory shrank to 59 MB 12 seconds after `EVICT`, to 36 MB after 42 seconds, and to 21 MB after reopening. According to the log, each run of the reclaim removed 1,000 pages (about 4 MB, the default of `BACKEND_SQLITE3_INCREMENTAL_VACUUM_BATCH_PAGES`). At the default interval of 3,600 seconds, that would free only about 4 MB an hour, even above the threshold (a calculation; we did not measure it with the default interval).
- With the threshold at 30 MB, the directory shrank as with 1 MB until closing, but stopped at 30 MB after reopening (21 MB with 1 MB).
- With `DELETE` instead of `EVICT`, the directory shrank in the same way (one run; tombstones are small).
- These parameters are read only at startup; they took effect when passed in `DittoConfig.systemParameters`.

**Not tested:** the reclaim at the default interval; why the reclaim with a 30 MB threshold stopped at 30 MB.

**Used in:** [Monitoring Storage](../../best-practices/deletion-and-storage.md#monitoring-storage), [Choosing DELETE, Soft Delete, or EVICT](../../best-practices/deletion-and-storage.md#choosing-delete-soft-delete-or-evict).

### The write-ahead log can grow to over 200 MB

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs. Five devices: two runs of 10 minutes |
| Setup | One device updated a document holding 1 KB of random data 10,000 times with `UPDATE`, awaiting one statement at a time, and incremented a COUNTER 10,000 times, and we measured the size of each file in the persistence directory, right after the writes and after closing. Separately, five devices synced for 10 minutes |

- **Write-ahead log**: after the 10,000 updates, the document store's `ditto_store/db.sql-wal` was 114 to 238 MB, and after the 10,000 increments, 164 to 238 MB. The attachment store's `ditto_attachments/db.sql-wal` was about 20 MB, although no attachment was used. The database file `db.sql` itself was 148 KiB.
- **The whole directory**: with three documents in the store, 149 to 273 MB after the writes. Closing removed both write-ahead logs: afterwards, the document store took 148 KiB, the attachment store 28 KiB, and the whole directory 6.6 to 7.2 MB, nearly all of it on-disk logs.
- With five devices (the setup of [An observer of 200 documents grows memory on every callback](performance-measurements.md#an-observer-of-200-documents-grows-memory-on-every-callback)) that synced for 10 minutes, two of them updating continuously, `ditto_system_info`, `ditto_store`, and `ditto_attachments` each took about 20 MB on every device at the end. `ditto_replication` took about 20 MB on the clients, and 79 and 159 MB on the hub, to which four devices were connected. With the on-disk logs (7 to 28 MB), the persistence directory of a store with 200 documents was 86 to 106 MB on the clients and 167 and 233 MB on the hub.

**Used in:** [Monitoring Storage](../../best-practices/deletion-and-storage.md#monitoring-storage).

### system:system_info keeps old rows of each storage value

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs |
| Setup | One device updated a document holding 1 KB of random data 10,000 times with `UPDATE`, awaiting one statement at a time, and incremented a COUNTER 10,000 times, and we read the storage keys of `system:system_info` right after the writes |

- The same key appears in several rows with different `timestamp` values. Read right after the 10,000 updates and 10,000 increments, `fs_usage_store_db_sql_wal` had 5 rows: the newest held 114 to 184 MB, the oldest the size before the writes (342 KB). `wal_current_size_bytes` and `wal_peak_size_bytes` had one row each, still with the value from before the writes (37,112).
- The values are recorded only periodically, so even the newest row can be behind: the file was already 164 to 238 MB. A query that takes one row without ordering by `timestamp` can get a much older value.

**Used in:** [Monitoring Storage](../../best-practices/deletion-and-storage.md#monitoring-storage).

### The on-disk logs kept about 100,000 writes

| | |
|---|---|
| Observed on | SDK 5.3.1, one run |
| Setup | One device updated a document holding 1 KB of random data continuously for 100 seconds (219,085 writes), awaiting one statement at a time, and we read the files in `ditto_logs` |

- Each write added seven debug lines, without values (see [Subscription arguments and document IDs appear in the logs of other devices](configuration-and-diagnostics.md#subscription-arguments-and-document-ids-appear-in-the-logs-of-other-devices)). A rotated file was about 0.62 MB with gzip and held about 48,000 lines, the log of about 6,900 writes.
- The compressed files stopped at 14 (8.7 MB): 15 files with the active one, which grew to about 20 MB before it rotated. Together, the files held about 686,000 lines, the log of about 98,000 writes. Those were the writes of the last 37 seconds or so, in which the device wrote faster than on average. At 10 writes a second, 100,000 writes are about 2.8 hours.
- The rotation size of 1 MB (`ROTATING_LOG_FILE_MAX_SIZE_MB`, 1 by default) probably refers to the compressed file; the active file grows far beyond 1 MB.

**Not tested:** how long the logs last on a device that mostly receives changes.

**Used in:** [On-disk logs and exporting them](../../best-practices/logging-and-observability.md#on-disk-logs-and-exporting-them).

## Deleted Data on Disk

### Most deleted and evicted values remain in the database files

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs. JavaScript SDK on macOS, without an encryption key (see [Data at Rest](../../best-practices/security.md#data-at-rest)) |
| Setup | 220 documents of about 1.5 KB, each holding a different string (standing in for an email address). We closed Ditto and searched the files in the persistence directory for the bytes of each string. Then we reopened, deleted 100 documents with `DELETE`, evicted 100 with `EVICT`, overwrote a field of one document, closed, and searched again |

- After closing, every value was found in `ditto_store/db.sql`, byte for byte (in a small store of a few dozen documents, in `db.sql-wal`; see [After close(), a small store keeps its values in the write-ahead log](persistence-directory.md#after-close-a-small-store-keeps-its-values-in-the-write-ahead-log)).
- After the removals and closing, most removed values were still in the files:

  | Removed with | Values still in the files after closing |
  |---|---|
  | `DELETE` (100 documents) | 59 to 66 |
  | `EVICT` (100 documents) | 98 to 100 |

  The removed documents no longer appear in queries, but their values can be read from the files. We think this is because SQLite leaves freed pages as they are (see [Evicting data does not free disk space at once](#evicting-data-does-not-free-disk-space-at-once)). We also think that fewer `DELETE` values remain because writing the tombstones reused some of the freed pages at once; we did not verify this.
- The old value of the overwritten field was not found after closing, also when the document was the same size (1.5 KB) as the others. This was one document only, not enough to say that overwriting a field removes its old value.
- With the incremental vacuum's threshold lowered to 64 KB and Ditto open for 25 seconds, the remaining values dropped to 3 to 5 for `DELETE` and 1 for `EVICT`. With the default threshold (100 MB), free space is not reclaimed until it exceeds the threshold (see [Evicting data does not free disk space at once](#evicting-data-does-not-free-disk-space-at-once)), so we think the values remain until new writes reuse the freed pages or the space is reclaimed.
- The on-disk logs do not contain document values (see [Subscription arguments and document IDs appear in the logs of other devices](configuration-and-diagnostics.md#subscription-arguments-and-document-ids-appear-in-the-logs-of-other-devices)).

- With an encryption key, a value that an encrypted store held was in none of its files after closing (see [In JavaScript, an encrypted store opens only with its key](javascript-sdk.md#in-javascript-an-encrypted-store-opens-only-with-its-key)).

**Not tested:** how long the values remain with the default settings; whether overwriting a field removes its old value in general (one document only).

**Used in:** [Data at Rest](../../best-practices/security.md#data-at-rest), [Authentication](../../best-practices/setup-and-lifecycle.md#authentication).
