# Errors

Every error the SDK returns implements `typesafe.TypeSafeError`. Unsuccessful HTTP statuses map onto
typed errors, and each typed error unwraps to `*APIError`, so `errors.As` finds both the specific
and the general form.

## HTTP statuses

| Status | Type |
| --- | --- |
| 400 | `*BadRequestError` |
| 401 | `*AuthenticationError` |
| 403 | `*PermissionDeniedError` |
| 404 | `*NotFoundError` |
| 422 | `*UnprocessableEntityError` |
| 429 | `*RateLimitError` (adds `RetryAfterMS *float64` and `RetryAfter() (time.Duration, bool)`) |
| 5xx | `*InternalServerError` |
| any other non-2xx | `*APIError` |

## Non-HTTP failures

| Type | Raised for |
| --- | --- |
| `*SDKError` | Invalid configuration or input, an unencodable body, an unreadable response. Never an unsuccessful status. |
| `*APIConnectionError` | The request never produced an HTTP response. |
| `*APITimeoutError` | The request exceeded its timeout; carries `Timeout time.Duration`. |
| `*APIResponseValidationError` | A success status whose body does not match the schema; carries `FieldPath`. |
| `*ScoreError` | A score question with an empty rubric. |

## APIError

`*APIError` carries the full response context:

| Field | Meaning |
| --- | --- |
| `Status` | HTTP status code |
| `Body` | Decoded JSON body, raw text for a non-JSON body, or `nil` |
| `RawBody` | The exact bytes received |
| `Headers` | Response headers |
| `Endpoint` | `"METHOD URL"`, with credentials, query, and fragment removed |
| `RequestID` | `x-typesafe-request-id`, or empty |
| `Message` | Human-readable detail extracted from the body |

`Error()` reads `<METHOD URL>: <status> <message> (request_id=<id>)`, omitting the parts that do not
apply.

## Handling

```go
response, err := client.SystemOne(ctx, state, questions)
if err != nil {
	var rateLimit *typesafe.RateLimitError
	var validation *typesafe.APIResponseValidationError
	var apiErr *typesafe.APIError
	var timeout *typesafe.APITimeoutError

	switch {
	case errors.As(err, &rateLimit):
		if wait, ok := rateLimit.RetryAfter(); ok {
			log.Printf("rate limited, retry after %v", wait)
		}
	case errors.As(err, &validation):
		log.Printf("invalid response field %q", validation.FieldPath)
	case errors.As(err, &apiErr):
		log.Printf("http %d (request_id=%s): %s", apiErr.Status, apiErr.RequestID, apiErr.Message)
	case errors.As(err, &timeout):
		log.Printf("timed out after %v", timeout.Timeout)
	default:
		log.Printf("system one failed: %v", err)
	}
	return err
}
```

Match most-specific first: `*RateLimitError`, `*AuthenticationError`, and the other subclasses also
match `*APIError`.

## Extractors

The same checks are available as helpers, each returning `(value, bool)`:

| Helper | Matches |
| --- | --- |
| `typesafe.AsAPIError(err)` | Any HTTP failure |
| `typesafe.AsRateLimitError(err)` | HTTP 429 |
| `typesafe.AsTimeoutError(err)` | A timeout |
| `typesafe.AsValidationError(err)` | A malformed success response |

```go
if apiErr, ok := typesafe.AsAPIError(err); ok {
	log.Printf("status=%d request_id=%s", apiErr.Status, apiErr.RequestID)
}
```

## Message extraction

The SDK derives `Message` from the response body, understanding the shapes the API and common
proxies produce:

| Body | Message |
| --- | --- |
| `{"error": "..."}` | the string |
| `{"error": {"message": "..."}}` | the nested message |
| `{"message": "..."}` | the string |
| `{"detail": "..."}` | the string |
| `{"detail": {"message": "..."}}` | the nested message |
| `{"detail": [{"loc": [...], "msg": "..."}]}` | `path: msg` joined with `; `, with the leading `body` location segment removed |
| a bare JSON string | the string |
| anything else | the raw body, truncated to 200 bytes with `…` |

An extracted message is never truncated; only the raw-body fallback is.
