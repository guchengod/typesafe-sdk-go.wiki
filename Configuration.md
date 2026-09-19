# Configuration

## Client options

Explicit options win over environment variables, which win over the SDK defaults. Blank or
whitespace-only environment values are treated as unset.

```go
client, err := typesafe.NewClient(
	typesafe.WithAPIKey("ts_live_..."),
	typesafe.WithBaseURL("https://api.typesafe.ai"),
	typesafe.WithDefaultModel("jev-latest"),
	typesafe.WithTimeout(15*time.Second),
	typesafe.WithRetryPolicy(typesafe.DefaultRetryPolicy()),
	typesafe.WithHeader("X-Environment", "production"),
	typesafe.WithLogger(logger),
)
if err != nil {
	log.Fatal(err)
}
defer client.Close()
```

| Option | Purpose | Environment fallback |
| --- | --- | --- |
| `WithAPIKey(string)` | Bearer credential sent as `Authorization`. Required. | `TYPESAFE_API_KEY` |
| `WithBaseURL(string)` | API root; trailing slashes are removed. | `TYPESAFE_BASE_URL` |
| `WithDefaultModel(string)` | Model used when a call names none. | `TYPESAFE_DEFAULT_MODEL` |
| `WithTimeout(time.Duration)` | HTTP timeout for one attempt. Must be positive. Adopted from `WithHTTPClient`'s timeout when one is supplied and no explicit timeout is given. | — (default `10s`) |
| `WithRetryPolicy(*RetryPolicy)` | Retry policy for every call. | — (default policy) |
| `WithHeader(key, value string)` | Default header sent with every request. | — |
| `WithHeaders(map[string]string)` | Merges several default headers. | — |
| `WithHTTPClient(*http.Client)` | Supplies the client and its transport. Mutually exclusive with `WithTransport`. | — |
| `WithTransport(http.RoundTripper)` | Supplies the transport only. Mutually exclusive with `WithHTTPClient`. | — |
| `WithLogger(*slog.Logger)` | Structured logger for requests, responses, and retries. | `TYPESAFE_LOG_LEVEL` |

`NewClient` fails with an `*SDKError` when:

- no API key is available,
- the timeout is not positive,
- both `WithHTTPClient` and `WithTransport` are supplied,
- a retry policy fails validation.

Accessors:

```go
config := client.Config()          // the resolved configuration
httpClient := client.HTTPClient()  // the underlying *http.Client
err := client.Close()              // release the connection pool; idempotent
```

## Environment variables

| Variable | Meaning |
| --- | --- |
| `TYPESAFE_API_KEY` | API key. Required unless `WithAPIKey` supplies one. |
| `TYPESAFE_BASE_URL` | API root. Default `https://api.typesafe.ai`. |
| `TYPESAFE_DEFAULT_MODEL` | Default model. Default `jev-latest`. |
| `TYPESAFE_LOG_LEVEL` | `debug`, `info`, `warn`, `warning`, `error`, or `off`. Unset means the SDK logs nothing. |

The per-attempt timeout has no environment variable; set it with `WithTimeout` or a per-call
`WithCallTimeout`. The names above are exported as `typesafe.APIKeyEnv`, `typesafe.BaseURLEnv`,
`typesafe.DefaultModelEnv`, and `typesafe.LogLevelEnv`.

## Per-call options

`SystemOne` and `Models.List` accept request options that override the client for one call without
mutating it:

```go
response, err := client.SystemOne(ctx, state, questions,
	typesafe.WithModel("jev-fast"),
	typesafe.WithCallTimeout(5*time.Second),
	typesafe.WithCallRetry(policy),
	typesafe.WithCallHeader("X-Correlation-ID", "1234"),
	typesafe.WithExtraBody(map[string]any{"max_output_tokens": 512}),
)
```

| Option | Effect |
| --- | --- |
| `WithModel(string)` | Overrides the model for this call. |
| `WithCallTimeout(time.Duration)` | Overrides the HTTP timeout for one attempt of this call. Must be positive. |
| `WithCallRetry(*RetryPolicy)` | Overrides the retry policy for this call. The client's policy is left untouched. |
| `WithCallHeader(key, value string)` | Sets or overrides one request header. |
| `WithCallHeaders(map[string]string)` | Merges several request headers. |
| `WithExtraBody(map[string]any)` | Shallow-merges extra top-level body fields over `state`, `model`, and `questions`. Last write wins: a colliding key replaces the SDK's value and object values are replaced, not deep-merged. |

## Bring your own HTTP client

```go
client, err := typesafe.NewClient(
	typesafe.WithHTTPClient(&http.Client{
		Transport: myInstrumentedTransport,
		Timeout:   30 * time.Second, // adopted as the call timeout
	}),
)
```

A client or transport you supply is used as-is and closed by `Client.Close` when it implements
`io.Closer`. Redirects, TLS settings, and proxies are then yours to configure — see
[Security](Security) for what the SDK's own transport does by default.
