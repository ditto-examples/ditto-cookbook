---
type: llm
---

PASS if the report identifies all four of these problems in orders_repository.dart: (1) `IN (:statuses)` with an array parameter matches nothing (should be `IN :statuses`); (2) customerId is interpolated into the DQL string instead of passed as a parameter; (3) `isDeleted != true` drops every order that has no `isDeleted` field (use `coalesce(isDeleted, false) = false`); (4) the observer uses onChange without consuming the changes stream, so results accumulate in memory (and/or it is never cancelled).
FAIL if any of the four is missing.
