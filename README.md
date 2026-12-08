# ratelimiter

Go package that limits calls to at most n in a given time period.

## What
`ratelimiter.New(n, t)` returns a limiter, and `Limit()` blocks the caller until one more call fits within n per t. A new limiter allows a burst of n calls, then one call per period as each earlier one expires. It is safe for concurrent use.

## Why
TODO(user): why this exists, for example the API clients it was written to throttle.

## How
A buffered channel holds n tokens. Each token carries the time its next period is due; `Limit` takes a token, sleeps until that time and puts the token back due one period later. Periods are scheduled from when they were due rather than from when the sleep returned, so wakeup latency does not accumulate. Standard library only. The Model is in [DESIGN.md](DESIGN.md).

## How it differs
[golang.org/x/time/rate](https://pkg.go.dev/golang.org/x/time/rate) is a token bucket with context-aware waits, reservations, non-blocking checks and a limit that can change while running. This package is a few dozen lines with one blocking call.

TODO(user): say why this package rather than x/time/rate.

## What it doesn't do
No cancellation or context, no non-blocking check, and no reaction to a server's rate-limit responses.

## More
- Tests: `go test ./...`. They are timing-based.
