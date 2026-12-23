# Transaction Behavior

How transactions behave on one device: what other reads, writes, and incoming changes do while a read-write transaction or a large statement runs, which parallel read-then-write sequences lose updates, how long transactions are logged, and what a deadlocked transaction does. How each SDK's transaction API fails, and what its shutdown waits for, is on the page of that SDK: [Flutter](flutter-sdk.md), [JavaScript](javascript-sdk.md), [Kotlin](kotlin-sdk.md), or [Swift](swift-sdk.md). How the tests were run, and what they did not cover, is described in [How We Tested](how-we-tested.md). The rules that follow from these observations are in [Transactions](../../best-practices/transactions.md), [Resource Cleanup and Shutdown](../../best-practices/setup-and-lifecycle.md#resource-cleanup-and-shutdown), and [Platform Differences](../platform-differences.md).

**In brief**

- While a read-write transaction is open, other reads see only committed data, other writes wait, and changes from other devices reach neither the store nor observers until it ends, also when it only reads. A large statement holds them up in the same way, on the writing and on the receiving device ([Reads outside a read-write transaction see only committed data](#reads-outside-a-read-write-transaction-see-only-committed-data), [Incoming changes wait while a read-write transaction is open](#incoming-changes-wait-while-a-read-write-transaction-is-open), [Large statements delay incoming changes and local writes](#large-statements-delay-incoming-changes-and-local-writes)).
- On one device, read-then-write sequences that run in parallel lose updates without an error, while the same sequences in transactions, or `UPDATE ... SET n = n + 1` statements, do not ([Parallel writes are safe, but parallel read-modify-write loses updates](#parallel-writes-are-safe-but-parallel-read-modify-write-loses-updates)).
- With the default parameters, a long transaction is logged only when another write waits for it: after 30 seconds of waiting, a warning names the transaction's hint. The tracing of long transactions is off by default ([A write that waits for a transaction is logged as a warning after 30 seconds](#a-write-that-waits-for-a-transaction-is-logged-as-a-warning-after-30-seconds)).
- A deadlocked transaction blocks the store but does not end the process ([A deadlocked transaction does not end the process](#a-deadlocked-transaction-does-not-end-the-process)).
- What each SDK does with `store.execute` inside a transaction, nested transactions, statements that are not awaited, and `close()` during a transaction is on the SDK pages: [Flutter SDK Behavior](flutter-sdk.md), [JavaScript SDK Behavior](javascript-sdk.md), [Kotlin SDK Behavior](kotlin-sdk.md), and [Swift SDK Behavior](swift-sdk.md).

## Concurrency, Waiting, and Long Transactions

### Reads outside a read-write transaction see only committed data

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs; every run gave the same result |
| Setup | One device. While a read-write transaction that had inserted a document was open, we started a read-only transaction, a `SELECT` and an `INSERT` through `store.execute`, a second read-write transaction, and, inside the open transaction, a nested read-only transaction. We also read `commitID` inside and after a transaction, ended transactions by returning `'rollback'` and by throwing, wrote in a read-only transaction, and used a stored `Transaction` after its callback had returned |

- While a read-write transaction is open, a read-only transaction and a `SELECT` through `store.execute` complete at once and return the state before the commit, without the document that the open transaction inserted. A read-only transaction nested inside the read-write transaction does not see the outer transaction's writes either.
- A second read-write transaction and an `INSERT` through `store.execute` wait until the first transaction has ended, and then succeed.
- The `commitID` of a `tx.execute` result is `null` inside the transaction. The same `QueryResult`, returned from the callback, has a `commitID` (for example, 5) after `transaction()` has completed.
- Returning `'rollback'` discards the writes, and `transaction()` returns `'rollback'`. A callback that throws also rolls back, and the exception reaches the caller unchanged.
- A write in a read-only transaction fails with `A mutating DQL query was attempted using a read-only transaction.`
- A `Transaction` object that is kept and used after its callback has finished fails with `No active write transaction found with id <uuid>. Active write transaction id: None`.

**Used in:** [Concurrency and Duration](../../best-practices/transactions.md#concurrency-and-duration), [Transaction Rules](../../best-practices/transactions.md#transaction-rules).

### Incoming changes wait while a read-write transaction is open

| | |
|---|---|
| Observed on | SDK 5.3.1: three runs with both peers in one process, and one with each peer in its own process; the results were the same. The 15-second transaction and the local cases at the end: SDK 5.1.0 and 5.2.0, one run each |
| Setup | Two peers. While the receiving device held a read-write transaction open for 3 seconds (in another case, 15 seconds), the other peer updated a document, and we timed when the update appeared in the receiver's store and in its observer. Variants: a transaction that only ran `SELECT`, with and without `isReadOnly: true`, and one `UPDATE` statement on the receiver that rewrote 50,000 documents. Meanwhile, we also read the receiver's store. On one device, we also ran small writes and reads during a 50,000-document `UPDATE`, during a transaction, and during a `SELECT` that read 50,000 documents |

- An update written while the receiver held a read-write transaction open for 3 seconds appeared neither in its store nor in its observer until right after the transaction ended, about 2.8 seconds after it was sent. The sender's write had completed in 0 to 6 ms, so what waited was applying the change on the receiver. With each peer in its own process, the result was the same, so it is not a consequence of running both peers in one process.
- A transaction that ran only `SELECT` held the update back in the same way unless it was marked read-only. During an `isReadOnly: true` transaction, the update arrived in about 20 ms, as it does otherwise.
- A transaction held open for 15 seconds delayed the update to about 14.8 seconds, right after it ended. 14 seconds after the transaction began, each peer's presence still showed the other.
- While one `UPDATE` statement rewrote 50,000 documents on the receiver (about 0.3 seconds), the update waited as well and arrived right after the statement ended.
- In every case, reads of the receiver's store did not wait (at most 10 ms each).
- On one device, the pattern was the same: during a 50,000-document `UPDATE` or a transaction, other small writes waited until it ended (186 to 352 ms), while reads returned in 1 to 2 ms. A heavy `SELECT` that read 50,000 documents (100 to 190 ms) did not make other reads or writes wait. In every case, the JavaScript event loop kept running (the largest delay was 6 to 7 ms).
- A bulk rewrite split into statements of 1,000 documents with an indexed condition delayed incoming changes by at most about 50 ms (see [Large statements delay incoming changes and local writes](#large-statements-delay-incoming-changes-and-local-writes)).

**Not tested:** whether the connection dropped and reconnected while the transaction was held open for 15 seconds.

**Used in:** [Concurrency and Duration](../../best-practices/transactions.md#concurrency-and-duration), [Transaction Rules](../../best-practices/transactions.md#transaction-rules).

### Large statements delay incoming changes and local writes

| | |
|---|---|
| Observed on | SDK 5.3.1, three runs |
| Setup | Writing device (both peers in one process): one device rewrote 50,000 documents, either with one `UPDATE` or in 50 statements of 1,000 documents selected by an indexed condition, while the other peer sent an update every 50 ms, and we measured how late each update appeared on the writing device. Receiving device (both peers in one process, and again with each peer in its own process): the other peer inserted 30,000 documents in one transaction, or 1,000 at a time in 30 statements, with and without 50 ms between the statements, while the receiving device timed its own small writes. The delay on the writing device was measured only with both peers in one process; in the tests of [Incoming changes wait while a read-write transaction is open](#incoming-changes-wait-while-a-read-write-transaction-is-open), we confirmed that a device waiting for its turn to write does not make the writes of another device in the same process wait |

| Case | Result |
|---|---|
| Writing device: one `UPDATE` of 50,000 documents | Took 0.68 to 0.73 s. The updates from the other peer were not applied meanwhile and were delayed by up to 0.67 to 0.71 s |
| Writing device: 50 statements of 1,000 documents with an indexed condition | 1.08 to 1.09 s in total. The updates were delayed by at most 30 to 48 ms (median 14 to 15 ms) |
| Receiving device: the other peer inserts 30,000 documents in one transaction | The receiver's own small writes (normally 0.5 to 0.7 ms) waited up to 1.37 to 1.49 s while the documents were applied (2.2 to 2.3 s until all 30,000 were present). With each peer in its own process: up to 1.42 to 1.85 s |
| Receiving device: 30 statements of 1,000 documents | Up to 0.77 to 0.81 s. With each peer in its own process: 0.78 to 0.81 s |
| Receiving device: 30 statements of 1,000 documents, 50 ms apart | Up to 0.36 to 0.39 s |

- On the writing device, the updates waited as in [Incoming changes wait while a read-write transaction is open](#incoming-changes-wait-while-a-read-write-transaction-is-open). The maximum of 30 to 48 ms with split statements includes the observer's coalescing of about 34 ms (see [A device receives nearly every value of a fast-changing field](observer-behavior.md#a-device-receives-nearly-every-value-of-a-fast-changing-field)).
- On the receiving device, the waits were the same with each peer in its own process, so they are not a consequence of running both peers in one process. Applying received changes probably takes its turn to write, like a local write.
- A change split into several statements no longer appears at once on receiving devices (see [Large transactions and statements arrived all at once](subscriptions-and-replication.md#large-transactions-and-statements-arrived-all-at-once)).
- A screen that awaits a write, for example to respond to a button, can therefore appear frozen while the device takes in a large sync.

**Not tested:** the delay on the writing device with each peer in its own process.

**Used in:** [Concurrency and Duration](../../best-practices/transactions.md#concurrency-and-duration).

### Parallel writes are safe, but parallel read-modify-write loses updates

| | |
|---|---|
| Observed on | SDK 5.3.1: JavaScript and Kotlin (Android 16 emulator), three runs each; Flutter on macOS and Swift on macOS, one run each. The same pattern on every SDK |
| Setup | One device, in JavaScript. We started 500 operations at once with `Promise.all`, and compared them with awaiting one at a time: `INSERT` statements; `UPDATE c SET n = n + 1`; and a read-then-write sequence in the app (`SELECT`, add 1 to the value read, `UPDATE`). We also started the same sequence 100 times at once, each in its own `ditto.store.transaction`. In the other SDKs, the `UPDATE`, the read-then-write sequence, and the transactions were started at once in the same numbers: with `Future.wait` in Flutter, as coroutines on `Dispatchers.IO` in Kotlin (the transactions also on a dispatcher of 4 threads), and as tasks of a task group in Swift |

| Case | Result |
|---|---|
| 500 `INSERT` statements started at once with `Promise.all` | All succeeded, faster than awaiting one at a time: 322 to 596 ms against 487 to 903 ms |
| 500 `UPDATE c SET n = n + 1` started at once | `n` was exactly 500: each statement reads and writes as one unit |
| 500 read-then-write sequences started at once | `n` ended at 1 or 2: 498 or 499 updates were lost, and none of them raised an error |
| 100 read-then-write sequences started at once, each in a transaction | The transactions ran one after another, and `n` was exactly 100 (71 to 77 ms). Transactions that had to wait did not fail |

- **The other SDKs showed the same pattern**:

  | SDK | 500 `UPDATE c SET n = n + 1` | 500 read-then-write sequences | 100 sequences, each in a transaction |
  |---|---|---|---|
  | Flutter | `n` = 500 | `n` = 2 | `n` = 100, in 105 ms |
  | Kotlin | `n` = 500 | `n` = 2 | `n` = 100, in 462 to 557 ms on `Dispatchers.IO` and 290 to 393 ms on 4 threads |
  | Swift | `n` = 500 | `n` = 2 | `n` = 100, in 43 ms |

- In Kotlin and Swift, transactions that waited for each other did not stop the process, also with 100 of them at once.
- Running statements in parallel is not an error.
- This applies within one device. When other devices write at the same time, both `n = n + 1` and a transaction are resolved by last-writer-wins (see [Conditional updates on two offline devices both succeed](merge-behavior.md#conditional-updates-on-two-offline-devices-both-succeed)). To add up numbers across devices, use a `COUNTER`.

**Used in:** [Transactions](../../best-practices/transactions.md#transactions).

### A write that waits for a transaction is logged as a warning after 30 seconds

| | |
|---|---|
| Observed on | SDK 5.3.1, one run of 330 seconds with the default parameters, one of 65 seconds without another write, and three runs of 50 seconds with other parameters |
| Setup | A read-write transaction with a `hint` was held open, and a custom log callback (`Logger.setCustomLogCallback`) collected the lines that mentioned the hint, with the minimum log level at Debug. While it was open, an `INSERT` through `store.execute` waited for it. The parameters were passed in `DittoConfig.systemParameters` |
| Documentation | The SDK 5.3.0 release notes list two new parameters, `TRANSACTION_DURATION_BEFORE_INFO_LOGGING_MS` and `TRANSACTION_DURATION_BEFORE_WARNING_MS`, next to `TRANSACTION_TRACE_INTERVAL_MS` and `TRANSACTION_DURATION_BEFORE_LOGGING_MS` |

- **Default parameters**: `SHOW ALL` gave `transaction_trace_interval_ms` 0, `transaction_duration_before_logging_ms` 300000, and 0 for the two new parameters. A transaction that was open for 65 seconds while no app write waited logged no line about its duration at Info or above. While an app write waited for 330 seconds, no such line appeared either; the only sign was the line about the waiting write described next, and a Debug line at the end that named the time the lock was held (`transaction_complete:commit{...} ... lock_hold_ms=330001`).
- **A waiting write is logged**: `waiting for write transaction originator=User (dql-write-transaction) blocked_by=User (<hint>) [txn_id: 5] blocked_by_active_secs=30 elapsed_secs=30 queue_depth=3`. The line appeared at Debug at once and every 10 seconds, and at Warning from the 30th second of waiting. Ditto's own writes, such as `presence-update`, wait and are logged in the same way.
- **With tracing on** (`TRANSACTION_TRACE_INTERVAL_MS` 5000, `TRANSACTION_DURATION_BEFORE_LOGGING_MS` 10000, info after 20,000 ms, and warning after 30,000 ms), a line `Long-lived transaction is still running ... transaction.hint.operation=<hint> ... transaction.age.seconds=25` appeared at Info after 25 seconds, more lines at Warning from the 30th second on, and `Long-lived transaction has ended` at the end.
- With only `TRANSACTION_TRACE_INTERVAL_MS` set to 5000, no such line appeared within 50 seconds, because `TRANSACTION_DURATION_BEFORE_LOGGING_MS` was still 5 minutes. With only `TRANSACTION_DURATION_BEFORE_LOGGING_MS` set to 10000, one line appeared at the end of the transaction, at Info.

**Used in:** [Concurrency and Duration](../../best-practices/transactions.md#concurrency-and-duration).

## Deadlocked Transactions

### A deadlocked transaction does not end the process

| | |
|---|---|
| Observed on | SDK 5.3.1, one run, stopped by hand after 330 seconds |
| Setup | A read-write transaction deadlocked by a write through `store.execute` inside it (as in [In JavaScript, store.execute writes inside a transaction deadlock](javascript-sdk.md#in-javascript-storeexecute-writes-inside-a-transaction-deadlock)), with the minimum log level set to Error |
| Documentation | The JavaScript SDK's type definitions describe a deadlock detection for Node.js only: it ends the process when an asynchronous callback that Ditto called does not finish within a set time |

- `Ditto.hasDeadlockDetection()` returned `true`. Even so, the deadlocked transaction had neither ended the process nor settled after 330 seconds.
- From 120 seconds on, a line such as `ERROR ditto_small_peer_store: waiting for write transaction originator=User (dql-write-transaction) blocked_by=User (<hint>) [txn_id: 5] blocked_by_active_secs=120 elapsed_secs=120 queue_depth=3` was logged every 10 seconds, also for Ditto's own writes that waited. It was the only sign of the stuck transaction at this log level; the transaction's `hint` appears in it (see [A write that waits for a transaction is logged as a warning after 30 seconds](#a-write-that-waits-for-a-transaction-is-logged-as-a-warning-after-30-seconds)).

**Not tested:** which callbacks the deadlock detection applies to.

**Used in:** [Transaction Rules](../../best-practices/transactions.md#transaction-rules).
