# CLI

The repository ships a command-line client, `typesafe`, built on the standard library only. It
wraps the same `Client` the library exposes: same configuration, same retries, same typed errors.

## Install

```bash
# Latest release into $(go env GOPATH)/bin
go install github.com/guchengod/typesafe-sdk-go/cmd/typesafe@latest
```

Or download a prebuilt binary for your platform from
[Releases](https://github.com/guchengod/typesafe-sdk-go/releases) — darwin, linux, and windows, on
amd64 and arm64, with a `checksums.txt` alongside.

```bash
export TYPESAFE_API_KEY="ts_live_..."
typesafe version
```

## Commands

| Command | Purpose |
| --- | --- |
| `typesafe ask` | Ask named questions about a state (System One) |
| `typesafe models` | List the models available to the account |
| `typesafe version` | Print the CLI and runtime version |
| `typesafe help` | Print the command reference |

## Connection flags

Accepted by every command, before or after the command name. A flag given to the command wins over
the same flag given before it.

| Flag | Meaning |
| --- | --- |
| `--api-key string` | API key (default `$TYPESAFE_API_KEY`) |
| `--base-url string` | API root (default `$TYPESAFE_BASE_URL`) |
| `--timeout duration` | Timeout for one attempt (default `10s`) |
| `--retries int` | Retries after the first attempt (default `2`) |
| `--verbose` | Log requests and responses to stderr |

```bash
typesafe --api-key "$KEY" models
typesafe models --api-key "$KEY"     # equivalent
```

## ask

```bash
typesafe ask --state <state> [--model <name>] [<questions>] [--format json|text]
```

`--state` is what the questions refer to. It accepts:

| Form | Example |
| --- | --- |
| Inline JSON | `--state '{"body": "I was charged twice."}'` |
| A plain string | `--state "I was charged twice."` |
| A file | `--state @ticket.json` |
| Standard input | `--state -` |

A value that parses as JSON is sent as JSON; anything else is sent as a string.

Questions come from four places, and can be mixed:

```bash
# Convenience flags, each repeatable
--noul   'billing=Is this about billing?'
--choice 'queue=billing:Charges/refunds,technical:API issues,other'
--score  'urgency=routine,elevated,critical'

# Or a JSON object of named questions, inline, from a file, or from stdin
--questions '{"billing": {"type": "noul", "instructions": "Is this about billing?"}}'
--questions @questions.json
--questions -
```

* `--choice` labels are `label` or `label:description`; a label without a description is sent as
  `null`, exactly like `typesafe.NewChoice`.
* A name may be defined only once across `--questions` and the convenience flags.
* Without any of the four, the command fails before sending anything.

Reading a ticket from stdin and piping the answers into `jq`:

```bash
cat ticket.txt | typesafe ask --state - --noul 'spam=Is this spam?' | jq '.answers.spam.noul'
```

Asking several questions at once, with a readable summary:

```bash
typesafe ask \
  --state @ticket.json \
  --model jev-latest \
  --noul 'billing=Is this about billing?' \
  --choice 'queue=billing:Charges,technical:API issues,other' \
  --score 'urgency=routine,elevated,critical' \
  --format text
```

```text
model    jev-1.13.0
usage    Usage{input_tokens: 367, output_tokens: 69}
billing  noul 0.9900
queue    choice billing (confidence 1.00)
urgency  score 0.53 of 2 (confidence 0.20)
```

## models

```bash
typesafe models                # JSON
typesafe models --format text  # a table
```

```text
NAME         RELEASE                           DESCRIPTION
jev-latest   2026-09-10T18:38:01.391457+00:00  The latest iteration of TypeSafe's System One Model: Jev
```

## Output

`--format json` (the default) prints the API response indented, so it pipes into `jq` and friends.
`--format text` prints a summary: the model, the token usage, and one line per answer.

Ask output carries only the API payload — `model`, `usage`, and `answers` — so a pipeline sees
exactly what the API returned and nothing else.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | Usage or input error; nothing was sent |
| `2` | The API returned an unsuccessful status |
| `3` | The request never reached the API |

```bash
if ! typesafe ask --state @ticket.json --noul 'spam=Is this spam?' > answer.json; then
  case $? in
    2) echo "the API rejected the request" >&2 ;;
    3) echo "could not reach the API" >&2 ;;
    *) echo "bad invocation" >&2 ;;
  esac
  exit 1
fi
```

## Diagnostics

`--verbose` logs the wire traffic to stderr through the SDK's `log/slog` logger, with credential
headers redacted:

```bash
typesafe ask --state @ticket.json --noul 'q=Is this spam?' --verbose >answer.json
```

```text
time=... level=DEBUG msg=request.wire method=POST url=https://api.typesafe.ai/v1/systemone headers="map[Authorization:*** ...]"
time=... level=INFO msg=response method=POST url=https://api.typesafe.ai/v1/systemone status=200 elapsed_ms=412 request_id=req_...
```

Errors go to stderr prefixed with `typesafe:`, carrying the same detail the library's typed errors
do — status, message, and request id:

```text
typesafe: GET https://api.typesafe.ai/v1/models: 401 Cannot authenticate with the server. (request_id=req_01a0b7e2...)
```

## Building from source

```bash
go build ./cmd/typesafe
```

Cross-compile for a release target the way the release workflow does:

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -trimpath -ldflags "-s -w" ./cmd/typesafe
```
