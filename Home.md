# TypeSafe AI Go SDK — Wiki

Go SDK for [TypeSafe AI](https://typesafe.ai) — deterministic evaluation models that answer
classification and rating questions about any text or JSON you already have.

Ask up to dozens of questions in one call, and get back probabilities, labels, and rubric scores
instead of free-form text you have to parse.

```go
client, err := typesafe.NewClient() // reads TYPESAFE_API_KEY
if err != nil {
	log.Fatal(err)
}
defer client.Close()

response, err := client.SystemOne(ctx, state, typesafe.Questions{
	"billing": typesafe.NewNoul("Is this message about billing?"),
	"queue": typesafe.NewChoice(
		map[string]any{"billing": nil, "technical": nil},
		typesafe.WithInstructions("Which queue should handle this ticket?"),
	),
	"urgency": typesafe.NewScore(
		[]any{"routine", "elevated", "critical"},
		typesafe.WithInstructions("How urgent is this?"),
	),
})
```

---

## Guides

| Page | Covers |
| --- | --- |
| [Use Cases](Use-Cases) | What people build with it, with a worked triage example |
| [Questions](Questions) | The noul, choice, and score primitives, their options, and raw questions |
| [Responses](Responses) | Response accessors and the decoding rules |
| [Custom Response Models](Custom-Response-Models) | Decoding straight into your own struct with `SystemOneAs` |
| [CLI](CLI) | The `typesafe` command: install, flags, output formats, exit codes |
| [Configuration](Configuration) | Client options, environment variables, per-call options |
| [Retry Policy](Retry-Policy) | Retries, backoff, and the retry budget |
| [Errors](Errors) | The typed error taxonomy and how to match it |
| [Logging](Logging) | Structured logging and credential redaction |
| [Security](Security) | Redaction, protected headers, redirects, bounded reads, TLS |
| [Concurrency](Concurrency) | Sharing one client across goroutines |
| [Examples](Examples) | Runnable programs in the repository |

---

## At a glance

| | |
| --- | --- |
| Module | `github.com/guchengod/typesafe-sdk-go` |
| Requires | Go 1.26 or newer |
| Dependencies | None — `net/http`, `encoding/json`, `log/slog` |
| API key | `TYPESAFE_API_KEY`, or `typesafe.WithAPIKey` |
| Endpoints | `POST /v1/systemone`, `GET /v1/models` |
| Reference | [pkg.go.dev](https://pkg.go.dev/github.com/guchengod/typesafe-sdk-go) |
| Releases | [github.com/guchengod/typesafe-sdk-go/releases](https://github.com/guchengod/typesafe-sdk-go/releases) |

---

## Concepts in one minute

One call, `SystemOne`, evaluates a set of questions against a state:

- **State** — the content the questions refer to. Any JSON-encodable value: a string, a map, a
  struct, or an array. A ticket, a message, a document, a model's answer, or a record from your
  database.
- **Questions** — a map of names you choose to questions. The names are how you read the answers
  back, so name them after the decision they support (`"queue"`, `"is_spam"`, `"urgency"`).
- **Answers** — a response keyed by those names, one answer per question, whose type always matches
  the question's type. The response also reports the model that answered and the token usage.
