# Responses

`SystemOne` returns a `*SystemOneResponse`:

```go
response.Model             // the model that answered; may differ from the requested alias
response.Usage             // Usage{InputTokens, OutputTokens *int} — nil when not reported
response.Answers           // map[string]Answer, keyed by question name
response.Nouls()           // map[string]*NoulAnswer
response.Choices()         // map[string]*ChoiceAnswer
response.Scores()          // map[string]*ScoreAnswer
response.RawRequestID()    // x-typesafe-request-id, or ""
response.RequestID()       // (string, error) — errors when the header is absent
response.RawBody()         // the payload exactly as received
response.RawHTTPResponse() // (*http.Response, error)
```

Answers carry the primitive's data:

| Type | Fields |
| --- | --- |
| `NoulAnswer` | `Type`, `Noul` |
| `ChoiceAnswer` | `Type`, `Choice`, `Confidence`, `Probabilities map[string]float64` |
| `ScoreAnswer` | `Type`, `Score`, `Confidence`, `Legend map[int]any`, `Probabilities map[int]float64` |

`ScoreAnswer.MarshalJSON` encodes `Legend` and `Probabilities` with their integer levels as JSON
object keys, so a response round-trips.

`Usage` is a value type with a `String` method, so `fmt.Println(response.Usage)` prints
`Usage{input_tokens: 492, output_tokens: 72}`.

## Grouped accessors

`Answers` holds every answer; the three accessors narrow it by kind and always return the same
objects:

```go
response.Answers["queue"] == response.Choices()["queue"] // same pointer
```

## Decoding rules

- `model` and `usage` are required. A success response missing either — or holding a field of the
  wrong shape, including an explicit `null` — is reported as an `*APIResponseValidationError`
  naming the dotted field path, such as `answers.tone.confidence`.
- `answers` is optional and defaults to empty. An explicit `null` is malformed, because `null` is
  not a JSON object.
- An answer whose `type` is not `noul`, `choice`, or `score` is dropped from `Answers` and the
  grouped accessors, so a newer server cannot break an older client. It stays reachable through
  `RawBody()`, and the SDK logs a warning naming it.
- `client.Models.List(ctx)` returns a `*ListModelsResponse`; every field of every model (`name`,
  `description`, `release_date`) is required.

A malformed response is never silently coerced into a plausible one: a missing probability, a
`null` where a number belongs, or a non-integer rubric level all surface as an error naming the
field, rather than a zero value you might act on.

```go
_, err := client.SystemOne(ctx, state, questions)
var validation *typesafe.APIResponseValidationError
if errors.As(err, &validation) {
	log.Printf("bad field: %s", validation.FieldPath) // e.g. answers.urgency.legend.x
}
```

## HTTP metadata

```go
requestID := response.RawRequestID()            // "" when the header is absent
requestID, err = response.RequestID()          // error instead of ""

raw, err := response.RawHTTPResponse()         // status, headers, and the originating request
body := response.RawBody()                     // exactly what the server sent
```

`MarshalJSON` encodes only the API payload — `model`, `usage`, and `answers` — so HTTP metadata
never leaks into a serialized response.
