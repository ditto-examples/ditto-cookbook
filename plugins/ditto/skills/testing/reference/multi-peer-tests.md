# Multi-Peer Sync Tests

Testing concurrent edits, merges, deletion propagation, relay, and attachments across peers, from `§ Testing on Multiple Devices` and `§ Several peers in one test process`, for every SDK. The helpers and the test for each SDK are `multi-peer-test` in `../examples/<sdk>/` and the *Several peers in one test in <SDK>* section of its page.

## Testing on Multiple Devices

Concurrent edits, merges, deletion propagation, multi-hop relay, and attachment fetching across peers can only be tested with sync running between real Ditto instances. Most of these tests do not need several physical devices: several instances in one test process can sync with each other over TCP on localhost (see the next section).

- **Small-peers-only sync** requires an **offline license token** from Ditto: starting sync fails until a valid token has been set with `setOfflineOnlyLicenseToken` (see [Initializing Ditto](../../guide/reference/best-practices/setup-and-lifecycle.md#initializing-ditto)). Without a token, tests are limited to a single local store. Keep the token out of source control; pass it to tests from a CI secret.
- **Sync through Ditto Server** requires a Ditto Server database for testing. Use separate databases (apps) for development, staging, and production, or one database per developer; developers who share a database can prefix collection names to isolate their test data. There is no Ditto Server mock for CI, so run these tests against a test database.
- **Offline scenarios:** To simulate a Ditto Server outage while keeping peer-to-peer sync, let the app authenticate first and then block the Ditto Server host at the network level; blocking it before authentication makes sync fail entirely.

### Several peers in one test process

Helpers for multi-peer tests open several small peers in one test process and connect them over TCP on `127.0.0.1` only (see [A device that only connects over TCP also listens for TCP connections](../../guide/reference/knowledge/observations/connections-and-presence.md#a-device-that-only-connects-over-tcp-also-listens-for-tcp-connections)):
- Each peer has its own persistence directory, and all peers share one Database ID.
- Each group of peers needs its own port and Database ID. Pass different values when a test opens two groups (two stores, for example) and in test processes that can run at the same time on one machine (parallel CI jobs). In our testing, a second hub listened on a port that another Ditto hub already used, without an error, and a client that reconnected then moved to the newer hub and mixed the documents of both groups; with different Database IDs, the groups did not mix, and the test failed visibly (see [A second hub listened on a port already in use without an error](../../guide/reference/knowledge/observations/connections-and-presence.md#a-second-hub-listened-on-a-port-already-in-use-without-an-error) and [Devices with different Database IDs do not sync](../../guide/reference/knowledge/observations/persistence-directory.md#devices-with-different-database-ids-do-not-sync)).
- Peer-to-peer transports are disabled, so a test never connects to devices nearby.
- `whileDisconnected` stops sync on every peer, runs the writes, and reconnects the peers. Writes made inside it are concurrent, like edits on devices that are offline at the same time. Writes made while the peers are connected reach the other peers within milliseconds and do not test a merge.
- `waitForConvergence` waits, with a timeout, until every peer returns the same rows.

```sql
-- Test: concurrent edits of different line items both survive
-- On the first peer, before the peers disconnect:
-- Arguments: {"order": {"_id": "order-1", "items": {"item-1": {"productId": "p1", "quantity": 1}}}}
INSERT INTO orders DOCUMENTS (:order)

-- While disconnected, on the first peer:
-- Arguments: {"id": "order-1"}
UPDATE orders SET items.`item-1`.quantity = 3 WHERE _id = :id

-- While disconnected, on the second peer:
-- Arguments: {"id": "order-1", "item": {"productId": "p2", "quantity": 1}}
UPDATE orders SET items.`item-2` = :item WHERE _id = :id

-- After reconnecting, every peer converges on two items: item-1 with
-- quantity 3 and item-2 with productId p2
-- Arguments: {"id": "order-1"}
SELECT * FROM orders WHERE _id = :id
```

The helpers and this test for each SDK: [Several peers in one test in Flutter](../../guide/reference/best-practices/platforms/flutter.md#several-peers-in-one-test-in-flutter) · [JavaScript](../../guide/reference/best-practices/platforms/javascript.md#several-peers-in-one-test-in-javascript) · [Kotlin](../../guide/reference/best-practices/platforms/kotlin.md#several-peers-in-one-test-in-kotlin) · [Swift](../../guide/reference/best-practices/platforms/swift.md#several-peers-in-one-test-in-swift).

This setup does not cover the following, so keep a few tests on real devices:
- All peers share one clock. Clock skew between devices is not simulated.
- Only TCP is exercised. Bluetooth LE, P2P Wi-Fi, LAN discovery, permissions, and app lifecycle need real devices. Two iOS simulators on one Mac can also sync over AWDL: in our testing, two simulators with only AWDL enabled synced, and with AWDL also disabled, so that no transport was enabled, they did not. The simulators share the Mac's network, so such a test checks that your app syncs with the transport configuration it sets, not how AWDL behaves over the air (see [Two iOS simulators synced over AWDL alone](../../guide/reference/knowledge/observations/connections-and-presence.md#two-ios-simulators-synced-over-awdl-alone)). Two physical iPads needed 2.7 to 3.3 seconds to find each other over Bluetooth LE and 2.1 to 2.5 seconds over AWDL, where the simulators needed 0.6 to 1.5 seconds, so allow several seconds in a test on devices (see [Two iPads found each other over Bluetooth LE after about 3 seconds and over AWDL after about 2 seconds](../../guide/reference/knowledge/observations/physical-devices.md#two-ipads-found-each-other-over-bluetooth-le-after-about-3-seconds-and-over-awdl-after-about-2-seconds)). Three iPads needed 2.6 to 4.6 seconds over Bluetooth LE to see their first peer in 29 of 30 device-runs and 9.4 seconds in the other, so wait for the presence graph to list the peers instead of sleeping for a fixed time (see [Three iPads saw their first peer over Bluetooth LE after about 3 seconds and over AWDL after about 2 seconds](../../guide/reference/knowledge/observations/physical-devices.md#three-ipads-saw-their-first-peer-over-bluetooth-le-after-about-3-seconds-and-over-awdl-after-about-2-seconds)). Use at least three devices when your app has three or more peers, and repeat a device test with the order of the devices changed before you blame one device or iPadOS version: in a series of three iPads, the presence graph of one device lost all its peers in 4 of 10 paired runs over Bluetooth LE and those of the other two never did, and how often changed with the order in which the apps started, without the order explaining it alone (see [Over Bluetooth LE, one of three iPads lost all its peers from its presence graph more often than the other two](../../guide/reference/knowledge/observations/physical-devices.md#over-bluetooth-le-one-of-three-ipads-lost-all-its-peers-from-its-presence-graph-more-often-than-the-other-two)).
- A listening peer accepts at most 6 TCP connections by default (in our testing; see [A device accepts six TCP connections by default](../../guide/reference/knowledge/observations/connections-and-presence.md#a-device-accepts-six-tcp-connections-by-default)). The connections that a peer opened itself count toward the limit too (see [Transport Configuration](../../guide/reference/best-practices/setup-and-lifecycle.md#transport-configuration)). For a relay test, chain the peers: A listens, B listens and connects to A, and C connects to B.

Scenarios worth covering (with the helpers above, or on real devices):
- Two devices edit **different fields** and the **same field** of one document while offline, then reconnect.
- Two devices add, edit, and remove entries of the same map (and, for comparison, the same array) while offline.
- One device deletes a document while another updates it (expect a [husk document](../../guide/reference/best-practices/deletion-and-storage.md#husk-documents)), and the same with a soft delete.
- A device that missed a soft delete while offline and then syncs only through a relay (see [Soft delete, subscriptions, and cleanup](../../guide/reference/best-practices/deletion-and-storage.md#soft-delete-subscriptions-and-cleanup)).
- A counter that one device recounts with `RESTART WITH`, or re-imports with an upsert, while another keeps incrementing it (see [RESTART](../../guide/reference/best-practices/data-modeling.md#restart) and [Writing documents that contain counters](../../guide/reference/best-practices/data-modeling.md#writing-documents-that-contain-counters)).
- Shutdown right after a write: the code waits until the hub confirms the write's `commitID` before `close()`, and the hub then has the document (see [Resource Cleanup and Shutdown](../../guide/reference/best-practices/setup-and-lifecycle.md#resource-cleanup-and-shutdown)).
- A user signs out of a shared device and another signs in: the first user's documents are gone and do not sync back after sync starts again (see [Switching users on a shared device](../../guide/reference/best-practices/setup-and-lifecycle.md#switching-users-on-a-shared-device)).
- A device behind a relay with narrower subscriptions (see [Multi-hop relay](../../guide/reference/best-practices/sync-and-subscriptions.md#multi-hop-relay)).
- Attachments created offline and fetched by other peers later (see [Availability](../../guide/reference/best-practices/attachments.md#availability)).
- Each transport your users rely on, including Bluetooth LE as the only transport (on real devices).

See the [testing guide](https://docs.ditto.live/sdk/latest/deployment/testing) for environment setup and offline simulation.
