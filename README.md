# @lamartinecabral/web-search

A TypeScript/ESM client for web search and page-content extraction in RAG workflows. It exposes one API and selects an available backend automatically.

## Requirements

- Node.js 24 or newer
- Network access to the selected provider's API
- An API key for Ollama, Tavily, or Exa

## Installation

```bash
npm install @lamartinecabral/web-search
```

The package is ESM-only, so import it from an ES module:

```typescript
import { getWebSearchClient } from "@lamartinecabral/web-search";
```

## Usage

```typescript
const client = await getWebSearchClient({
  tavily: { apiKey: process.env.TAVILY_API_KEY },
});

const results = await client.webSearch(
  "latest developments in retrieval augmented generation",
);

for (const result of results) {
  console.log(result.title, result.url);
  console.log(result.snippet);
}

if (results[0]) {
  const page = await client.webFetch(results[0].url);
  console.log(page.title);
  console.log(page.content);
}
```

Create the client once and reuse it. `webSearch` returns `SearchResult[]`:

```typescript
{
  title: string;
  url: string;
  snippet: string;
}
```

`webFetch` returns a `FetchResult`:

```typescript
{
  title: string;
  content: string;
}
```

The returned title can be empty for providers that do not supply one. Both methods reject with an error when the selected backend cannot complete the operation.

## Backend selection

`getWebSearchClient` checks providers in this order:

1. Ollama, when `ollama.apiKey` is set
2. Tavily, when `tavily.apiKey` is set
3. Exa, when `exa.apiKey` is set

Only the first configured provider is used. If none has an API key, the function throws `Web search feature is not available`.

### Ollama

```typescript
const client = await getWebSearchClient({
  ollama: { apiKey: process.env.OLLAMA_API_KEY },
});
```

Uses Ollama's hosted `web_search` and `web_fetch` APIs.

To get an API key, sign in to or create an account on [Ollama](https://ollama.com), then create a key in [API key settings](https://ollama.com/settings/keys).

### Tavily

```typescript
const client = await getWebSearchClient({
  tavily: { apiKey: process.env.TAVILY_API_KEY },
});
```

Uses Tavily's Search and Extract APIs.

To get an API key, sign in to or create an account on the [Tavily Platform](https://app.tavily.com). Find or create a key in the dashboard's **API Keys** section.

### Exa

```typescript
const client = await getWebSearchClient({
  exa: { apiKey: process.env.EXA_API_KEY },
});
```

Uses Exa's Search and Contents APIs. Create an API key in the [Exa dashboard](https://dashboard.exa.ai/api-keys).

## Development

```bash
npm install
npm run typecheck
npm run lint
npm run build
```

Use `npm run lint:fix` to apply Biome fixes. `npm run build` emits JavaScript and declaration files to `dist/`; `prepack` runs the same build automatically. The project currently has no test script.

## License

ISC
