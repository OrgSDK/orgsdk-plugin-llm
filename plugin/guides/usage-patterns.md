# LLM Plugin — Classification & Extraction Patterns

## Choosing the Right Function

- **`evalBoolean`** — binary yes/no classification. Needs positive + negative examples.
- **`evalMultiCategory`** — tag text with one or more categories from a known list.
- **`evalStructured`** — extract typed data into a Zod schema. Most flexible.
- **`generate`** — free-form text generation. No schema enforcement.

## Structured Extraction Pattern

When extracting data from unstructured text (emails, documents, invoices):

1. Define a Zod schema with `.describe()` on every field — the LLM uses these as hints
2. Always check `result.data !== null` — on parse failure returns `{ error, data: null }`
3. Use `quality: "medium"` for simple extractions (faster, cheaper), `"high"` for complex ones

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

## Boolean Classification with Examples

Always provide concrete positive AND negative examples to set the boundary:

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

## Research Functions

- `querySearch` — knowledge-based search (not live web). Good for general reference.
- `summarizeText` — condense long text. Set `maxLength` in words.
- `synthesizeAnswer` — combine multiple findings into one answer with citations.
