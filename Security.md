# Security

The SDK is built for credentials that grant access to a production account.

## Credential redaction

The SDK redacts well-known credential headers, plus any header whose name contains `token` or
`secret`, from every record it logs. `NewRedactingHandler` extends the guarantee to records you
route through the SDK's logger. See [Logging](Logging).

## Protected headers

`Authorization`, `Accept`, `User-Agent`, `X-TypeSafe-SDK`, and `X-TypeSafe-Runtime` are applied
after your default and per-call headers and cannot be displaced, whatever case you spell them in.
Header names are canonicalized before merging, so `authorization` from a caller cannot shadow the
bearer token.

A caller-supplied `X-TypeSafe-Retry-Count` is stripped, and `Content-Type` is set only when the
request has a body.

## URL sanitization

Error endpoints are rendered as `"METHOD URL"` with userinfo, query parameters, and fragments
removed, so a credential embedded in a URL never reaches an error message or a log line.

```go
// https://user:secret@example.test/v1/models?token=x becomes:
// GET https://example.test/v1/models
```

## No redirects

The SDK's own client does not follow redirects. A redirected request would carry the API key to
another host and could replay a POST body there, so a 3xx response surfaces as an `*APIError`
instead. A client you supply is used as-is, so you can opt into redirect handling deliberately.

## Bounded responses

Response bodies are read through a 16 MB limit (`typesafe.MaxResponseBodyLimit`). An oversized
payload is rejected with a clear error rather than truncated into a confusing decode failure. Error
messages include at most `MaxErrorBodyLength` (200) bytes of an unrecognized body.

## Strict decoding

Missing fields, `null` where a value belongs, and wrong-typed fields in a success response are
reported as errors naming the field. Nothing is silently decoded into a zero value that reads as a
real answer — a missing probability is an error, not `0`. See [Responses](Responses).

## TLS

The SDK's own transport refuses TLS versions below 1.2, enables HTTP/2 when available, and pools
connections with a 30-second dial timeout. A transport you supply is used as-is.

```go
client, err := typesafe.NewClient(typesafe.WithTransport(myTransport))
```

## Credentials

```go
// Preferred: keep the key out of the source tree.
// export TYPESAFE_API_KEY="ts_live_..."

client, err := typesafe.NewClient()
```

The key is sent as a bearer token in the `Authorization` header and is never included in error
messages, log records, or the `Endpoint` field.
