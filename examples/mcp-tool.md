# Exposing x402-research as an MCP tool

[MCP](https://modelcontextprotocol.io) lets Claude (and other MCP clients) call
this service directly. The wrapper below holds the wallet, pays the x402
invoice, and hands the artifact straight back to the model.

## Minimal server

```ts
// mcp-x402-research.ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { x402Client, wrapFetchWithPayment } from "@x402/fetch";
import { ExactEvmScheme } from "@x402/evm/exact/client";
import { privateKeyToAccount } from "viem/accounts";
import { z } from "zod";

const BASE_URL = process.env.RESEARCH_URL ?? "http://localhost:4021";

const client = new x402Client().register(
  "eip155:*",
  new ExactEvmScheme(privateKeyToAccount(process.env.PRIVATE_KEY as `0x${string}`)),
);
const payFetch = wrapFetchWithPayment(fetch, client);

const server = new McpServer({ name: "x402-research", version: "0.1.0" });

server.tool(
  "search_papers",
  "Ranked scholarly search across arXiv, Crossref, and Semantic Scholar",
  {
    q: z.string().describe("Free-text search terms, passed to all three upstreams."),
    limit: z.number().optional().describe("Papers to return, 1–25. Each source is asked for this many before merging. Default 10."),
  },
  async (args) => {
    const url = `${BASE_URL}/search?q=${encodeURIComponent(args.q)}&limit=${args.limit ?? 10}`;
    const res = await payFetch(url);
    if (!res.ok) throw new Error(`GET /search → ${res.status}`);
    return { content: [{ type: "text", text: JSON.stringify(await res.json(), null, 2) }] };
  },
);

server.tool(
  "get_paper",
  "Paper metadata, abstract, TL;DR, and a two-sided citation graph",
  {
    id: z.string().describe("A DOI (`10.1038/nature14539` — raw slashes are fine), an arXiv id (`1706.03762` or `arXiv:1706.03762`), a Semantic Scholar paper id, or `CorpusId:…`."),
  },
  async (args) => {
    const url = `${BASE_URL}/paper/${encodeURIComponent(args.id)}`;
    const res = await payFetch(url);
    if (!res.ok) throw new Error(`GET /paper/:id → ${res.status}`);
    return { content: [{ type: "text", text: JSON.stringify(await res.json(), null, 2) }] };
  },
);

server.tool(
  "build_bibliography",
  "Formatted BibTeX and APA entries for a list of DOIs",
  {
    dois: z.string().describe("DOIs to format. De-duplicated; capped at 25 per call."),
    format: z.string().optional().describe("Output format. Default `both`."),
  },
  async (args) => {
    const url = `${BASE_URL}/bibliography`;
    const res = await payFetch(url, {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify({ dois: args.dois, format: args.format ?? "both" }),
    });
    if (!res.ok) throw new Error(`POST /bibliography → ${res.status}`);
    return { content: [{ type: "text", text: JSON.stringify(await res.json(), null, 2) }] };
  },
);

await server.connect(new StdioServerTransport());
```

## Wire it into Claude Desktop

`claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "x402-research": {
      "command": "npx",
      "args": ["tsx", "/absolute/path/to/mcp-x402-research.ts"],
      "env": {
        "PRIVATE_KEY": "0xYourFundedTestKey",
        "RESEARCH_URL": "http://localhost:4021"
      }
    }
  }
}
```

## Spending caps

Each GET /search call costs $0.002. Add a budget check to the
client so a runaway loop cannot drain the wallet:

```ts
let spentMicros = 0n;
const CAP_MICROS = 1_000_000n; // $1.00 in USDC atomic units

// Runs before every payment is signed; returning abort stops the payment.
// (x402 v2 receipts carry no amount, so the cap reads the requirement.)
client.onBeforePaymentCreation(async ({ selectedRequirements }) => {
  const amount = BigInt(selectedRequirements.amount);
  if (spentMicros + amount > CAP_MICROS) return { abort: true, reason: "x402 spend cap reached" };
  spentMicros += amount;
});
```

## Notes

- The tool descriptions above come from [`skill.md`](../skill.md) — keep them in
  sync so the model knows exactly what it is buying.
- Paying on Solana instead? Register `ExactSvmScheme` from `@x402/svm/exact/client`
  for `"solana:*"` on the same `x402Client`; the 402 challenge already advertises
  the Solana rail, so nothing on this server changes.
- Discovery for autonomous agents: [`/.well-known/x402`](../public/.well-known/x402).
