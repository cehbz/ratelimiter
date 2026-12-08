# ratelimiter: design

## Model
- **Rate limiter:** allows at most n calls per period t (`New(n, t)`). A call asks permission with `Limit`, which blocks until the call is allowed. A new limiter allows a burst of n calls at once. Each allowed call opens a period of length t, after which one more call is allowed; periods are counted from when each was due, so over many periods the rate is n per t with no drift. One limiter is shared by concurrent callers, and its copies share its state.
- **Unlimited limiter:** n ≤ 0 or t ≤ 0 makes a limiter whose `Limit` never blocks.

TODO(user): Two calls can return closer together than t by one wakeup's latency, so the limit holds on average and per scheduled time, not strictly between returns. Decide whether the limiter must guarantee a hard limit (see the open question in the handoff on tracker limits), and restate this entry to match.

## Tests
- Pending mark: `pending(t)`, called first in a model-level test, skips it unless `RUN_PENDING=1` is set; defined in `pending_test.go`.
- Model-level tests are in `ratelimiter_test.go` (package `ratelimiter_test`), run with `go test ./...`. They count calls over wall-clock windows of 10 to 100 ms, so a heavily loaded machine can fail them. Unit tests below the limiter go in `*_unit_test.go`.
