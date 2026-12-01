# Current execution contract

Requests have a 15-second I/O deadline and a 2 MB request/response limit. Token output defaults to 4096 and is capped at 128000. Provider error bodies are excluded from execution errors. Configure provider/model/baseURL in OrgSDK and attach an `llm` credential; fixtures do not call a live model.

Native OAuth providers receive only `{source: "byo", secret_accessToken}`. The host owns refresh. The first-party relay is retired.

## Historical source reference

The following describes the former author-source host; current npm and native credential behaviour above takes precedence.

# LLM

LLM-powered generation, evaluation, and research — classification, structured
extraction, free-form text generation, and knowledge synthesis. Works with
OpenRouter, Ollama Cloud, or any OpenAI-compatible endpoint.

## What it does

The `llm` plugin gives agent workflows language-model capabilities as safe
functions. It is the backbone of any "read unstructured text, produce typed
data" workflow — invoices → rows, emails → categories, transcripts → summaries.

Typical uses:

- **Structured extraction** — pull typed fields (invoice amount, currency,
  due date) out of free text and into a Zod-validated object.
- **Classification** — tag support tickets, route emails, or yes/no gating
  ("is this a shipping notification?").
- **Generation** — draft summaries, rewrite copy, compose replies.
- **Research** — search a knowledge base, summarise long documents, and
  synthesise a cited answer from multiple findings.

## Functions

| Function | Purpose |
|---|---|
| `evalStructured` | Extract typed data into a Zod schema. Most flexible. |
| `evalBoolean` | Binary yes/no classification with positive + negative examples. |
| `evalMultiCategory` | Tag text with one or more categories from a known list. |
| `generate` | Free-form text generation (no schema enforcement). |
| `querySearch` | Knowledge-based search (not live web). |
| `summarizeText` | Condense long text to a word-budget summary. |
| `synthesizeAnswer` | Combine multiple findings into one cited answer. |

The full function list (parameters, return types) is available per-plugin via
the `plugins:info` command in the dashboard.

## Credentials

Connect a single **API Token** from the Credentials tab (or plugin row). The
token is stored under the generic `llm/default` credential key and sent as a
Bearer header to whichever OpenAI-compatible endpoint is configured in plugin
settings. Changing the provider or baseURL does **not** require reconnecting.

Resolution order:

1. `llm/default` — the generic credential written by Connect (preferred).
2. `openrouter/default` or `ollama/default` — legacy per-provider bundles
   (fallback for existing installations).
3. Environment variables (`ORGSDK_LLM_API_KEY`, `OPENROUTER_API_KEY`, …).

The `provider` setting in plugin config only controls default model/baseURL
selection — it does not choose which credential bundle is used.

## Using it in a workflow

```typescript
// Describe the two details you want from the sample invoice.
const invoiceFields = z.object({
  provider: z.string().describe("Name of the supplier"),
  amount: z.number().describe("Total shown on the invoice"),
});

const invoice = await llm.evalStructured({
  text: "Invoice from Northside Paper. Total: $32.",
  schema: invoiceFields,
});

// Return either the extracted details or the reason they could not be read.
return invoice;
```

```typescript
// Teach the model which messages count as shipping updates.
const decision = await llm.evalBoolean({
  text: "Your parcel is on its way.",
  criteria: "Has the order shipped?",
  positiveExample: { text: "Your order has shipped.", matches: true },
  negativeExample: { text: "We received your order.", matches: false },
});

// A true result means the message describes a shipment.
return decision.result;
```

## Notes

- Always check `result.data !== null` on structured extraction — parse failures
  return `{ error, data: null }` rather than throwing.
- Use `quality: "medium"` for simple extractions (faster, cheaper) and
  `"high"` for complex ones.
- For deeper agent-facing patterns (choosing the right eval function,
  confidence thresholds), see `guides/usage-patterns.md`.
