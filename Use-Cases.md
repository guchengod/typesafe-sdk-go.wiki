# Use Cases

Every use case below is the same call: a `state` (the content) plus a map of named questions. The
question kind decides the answer shape.

| Use case | Typical questions | Answer kinds |
| --- | --- | --- |
| **Support ticket triage** — route work to the right queue before a human reads it | Which department? Is it about billing? How urgent is it? Is it a duplicate? | choice, noul, score |
| **Content moderation** — screen user-generated text at ingest | Is this spam or abuse? Which policy category? How severe? | noul, choice, score |
| **Intent and sentiment analysis** — turn free text into fields | What is the intent? What is the tone? Is the customer at churn risk? | choice, noul |
| **LLM output evaluation** — score a model's answer before showing it | Is it grounded in the source? Does it follow the format? How good is it? | noul, score |
| **Guardrails and routing for agent pipelines** — decide what runs next | Does this need a human? Is the input in scope? Which tool should handle it? | noul, choice |
| **Data labeling and enrichment** — tag a corpus or a backlog | Is this relevant to topic X? Project management vs. personal? | noul, choice |
| **Structured extraction** — pull fields out of unstructured records | Is the sender a company or an individual? Which product is named? | choice, noul |

## Worked example: triaging tickets as they arrive

```go
type Ticket struct {
	ID       int
	Subject  string
	Body     string
	Customer string
}

questions := typesafe.Questions{
	"queue": typesafe.NewChoice(
		map[string]any{
			"billing":   "Charges, refunds, invoices, or payment problems",
			"technical": "Bugs, crashes, or API problems",
			"account":   "Logins, access, or account settings",
			"other":     nil,
		},
		typesafe.WithInstructions("Which queue should handle this ticket?"),
	),
	"needs_human": typesafe.NewNoul(
		"",
		typesafe.WithInstructions("Does this ticket require a human response, or can it be automated?"),
	),
	"priority": typesafe.NewScore(
		[]any{"routine", "elevated", "critical"},
		typesafe.WithInstructions("How severe is this issue?"),
	),
}

for _, ticket := range tickets {
	state := map[string]any{"subject": ticket.Subject, "body": ticket.Body, "customer": ticket.Customer}

	response, err := client.SystemOne(ctx, state, questions)
	if err != nil {
		log.Printf("ticket %d: %v", ticket.ID, err)
		continue
	}

	answer := response.Choices()["queue"]
	log.Printf("ticket %d -> %s (%.2f) escalate=%v priority=%.1f",
		ticket.ID, answer.Choice, answer.Confidence, response.Nouls()["needs_human"].Noul > 0.5, response.Scores()["priority"].Score)
}
```

Each answer carries the confidence the model has in it, so you can automate the confident cases and
hand the uncertain ones to a person.

## Batch and stream

One client serves both. For high-volume work, share the client across goroutines and bound how many
calls are in flight — see [Concurrency](Concurrency).
