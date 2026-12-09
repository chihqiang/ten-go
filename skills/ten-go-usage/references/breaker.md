# breaker

Circuit breaker based on Google's SRE adaptive overload algorithm; protects downstream dependencies (databases, HTTP APIs, Redis, etc.) from cascading failures.

## Features

- **Google SRE algorithm**: computes the error rate over a sliding window and rejects requests probabilistically to avoid avalanches
- **Adaptive rejection**: a drop ratio derived from the rolling window decides each request; after a one-second forced-pass cooldown one probe request is always let through
- **Fail fast**: rejected requests return `ErrServiceUnavailable` immediately instead of waiting for a slow downstream
- **Custom error policy**: `DoWithAcceptable` excludes business errors such as 4xx, sensing downstream health precisely
- **Fallback support**: `DoWithFallback` runs fallback logic (cache, queue, friendly error) when a request is rejected
- **Promise mode**: `Allow` gives manual control over success/failure reporting
- **Global management**: share breakers by name; the `Do` helpers work out of the box

All implementations satisfy the `breaker.Breaker` interface; `NopBreaker()` returns one that
never rejects.

## Installation

```bash
go get github.com/chihqiang/ten-go/core/breaker
```

## Basic usage

```go
b := breaker.NewBreaker(breaker.WithName("payment-gateway"))

// Simple mode: count every non-nil error
err := b.Do(func() error {
    return callPaymentAPI(req)
})
if errors.Is(err, breaker.ErrServiceUnavailable) {
    // Request rejected, downstream unavailable
}
```

## Options

`NewBreaker(opts ...Option)` accepts:

| Option | Default | Effect |
| ------ | ------- | ------ |
| `WithName(name)` | `""` | Name used in logs and metrics |
| `WithWindow(d)` | `10s` | Statistical window; non-positive values are ignored |
| `WithK(k)` | `1.5` | Request amplification factor; smaller is more aggressive |
| `WithMinK(k)` | `1.1` | Lower bound for the amplification factor |
| `WithProtection(n)` | `5` | Low-traffic threshold; below it no request is rejected |
| `WithSREDefaults()` | — | SRE-book parameters: 2-minute window, K=2 |

## Fallback (DoWithFallback)

Runs fallback logic when the breaker rejects a request:

```go
err := b.DoWithFallback(func() error {
    return callPaymentAPI(req)
}, func(err error) error {
    // Return a cached result, enqueue for retry, or return a friendly error
    return serveCachedResult(req)
})
```

## Excluding business errors (DoWithAcceptable)

Precisely control which errors count as failures, so business errors such as `ErrNotFound` don't trip the breaker:

```go
err := b.DoWithAcceptable(func() error {
    return callPaymentAPI(req)
}, func(err error) bool {
    // true = "this error is acceptable, don't count it toward the breaker"
    return errors.Is(err, ErrNotFound) || errors.Is(err, ErrUnauthorized)
})
```

Use `DoWithFallbackAcceptable` to combine fallback and a custom error policy.

## Promise mode (manual control)

`Allow` suits scenarios that need to report results asynchronously:

```go
promise, err := b.Allow()
if err != nil {
    // Request rejected
    return err
}
// Report the result after executing the request
if success {
    promise.Accept()
} else {
    promise.Reject("upstream timeout")
}
```

## Global manager

Share breakers by name; useful when the same downstream is called from many places (consistent statistics):

```go
// Breakers with the same name are shared globally
err := breaker.Do("payment-gateway", func() error {
    return callPaymentAPI(req)
})

// Disable breaker protection for one call chain
breaker.NoBreakerFor("health-check")

// Registry management: inspect or release cached breakers
count := breaker.RegistrySize()          // number of cached breakers
breaker.RemoveBreaker("payment-gateway") // next lookup recreates it
nop := breaker.NopBreaker()              // a breaker that never trips
```

Names in the global registry are cached forever; keep their cardinality bounded (use route
templates such as `/users/{id}`, never concrete IDs) or release unused names with
`RemoveBreaker`.

## Context variants

Every `Do` method has a `DoCtx` variant: when the context is cancelled it returns the context error directly without executing the request:

```go
err := b.DoCtx(ctx, func() error {
    return callPaymentAPI(req)
})
```

## Method overview

| Method | Description |
| ------ | ------ |
| `Allow()` / `AllowCtx(ctx)` | Check whether the request is allowed; returns a Promise |
| `Do(req)` / `DoCtx(ctx, req)` | Execute the request; returns `ErrServiceUnavailable` when it is rejected |
| `DoWithAcceptable(req, acceptable)` | Custom error-acceptance policy |
| `DoWithAcceptableCtx(ctx, req, acceptable)` | Same as above, with context support |
| `DoWithFallback(req, fallback)` | Run fallback when the request is rejected |
| `DoWithFallbackCtx(ctx, req, fallback)` | Same as above, with context support |
| `DoWithFallbackAcceptable(req, fallback, acceptable)` | Fallback + custom error policy |
| `DoWithFallbackAcceptableCtx(ctx, req, fallback, acceptable)` | Same as above, with context support |
| `GetBreaker(name)` / `Do(name, req)` | Globally shared breakers |

## Notes

- **Don't swallow errors**: the breaker relies on accurate error feedback to compute the error rate; don't swallow real errors in the callback
- **Use it together with timeouts**: the breaker prevents cascading failures, but every call still needs a timeout to avoid goroutine buildup
- **Name your breakers**: a unique name lets logs distinguish different failure sources
- When rejections start, a warning log is emitted once, listing the last 5 failure reasons, making troubleshooting easier
