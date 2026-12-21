# math2-intel

Static, zero-token Codebase Intelligence hub for [`tamnd/math2`](https://github.com/tamnd/math2) (pinned to commit `35d5da104`).
All artifacts were extracted with **maximum LLM/semantic enrichment** from the public repository's non-sharded layer (code, schemas, workflows, Lean 4/compute modules, manifests, taxonomy, and docs) with zero secrets, tokens, or personal credentials.

## Browse Online

Open the GitHub Pages hub: **https://f1uxionf1uent.github.io/math2-intel/**

## Browse Locally (No LLM / No API Key)

```sh
git clone https://github.com/F1uxionF1uent/math2-intel.git && cd math2-intel && python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Contents & Deep Enrichment Metrics

| Directory | Tool | Extraction Depth & Key Metrics |
|---|---|---|
| `archify/` | Archify | **Verified 9/9 checks (0 errors/warnings):** 16 components, 18 connections, 4 focus views (incl. Trust & Signed Reviews), 4 cards (`math2.architecture.json` + `index.html`) |
| `understand-anything/` | Understand Anything | **Deep LLM semantic graph:** 40 nodes, 46 semantic edges, 6 architectural layers, 8-step onboarding tour, 4 domain flows, 6 hard invariants (`knowledge-graph.json` + `index.html`) |
| `graphify/` | Graphify (`0.9.112`) | **AST + deep semantic pass:** 3,131 nodes, 3,326 edges (3,298 `EXTRACTED`, 28 `INFERRED`), 397 labeled communities (10 semantic + 387 renamed AST), 22 doc↔AST cross-links, 60 MSC2020 skeleton links (`graph.html`, `GRAPH_REPORT.md`, `graph.json`) |
| `codebase-memory/` | `codebase-memory-mcp` (`0.13.0`) | **C index + deep impact synthesis:** 166 indexed files, 8,195 nodes, 8,854 edges, 6 deep hotspot impact analyses (`check_nodes.check` `fan_in=15`), `read_register` caller trace, 7 `Path.__truediv__` false positives explained, Lean 4 `Attr.lean` partial-parse implications (`index.html`, `summary.json`, `*.txt`) |
| `mem0/` | Mem0 (Local + [Cloud Dashboard](https://app.mem0.ai/dashboard)) | **Atomic distilled facts:** 20 curated local facts (`memories.json`, `mem0_local.db`) / **24 atomic cloud memories** under `user_id: math2-repo` (stray non-arch auth note removed) |

## Static vs. Official Local Dashboards (داشبوردهای استاتیک در برابر رسمیِ محلی)

| Tool | What Is Hosted Here | Status / Official Dashboard |
|---|---|---|
| **Graphify** | `graphify/graph.html` | **Native static HTML** emitted directly by Graphify |
| **Archify** | `archify/index.html` | **Native static HTML** (9/9 verified) emitted directly by Archify CLI |
| **Understand Anything** | `understand-anything/index.html` | **Custom static RTL export** (the official UI runs as a local Vite dev server, not static, and has no Persian UI yet) |
| **codebase-memory-mcp** | `codebase-memory/index.html` | **Custom static RTL snapshot** of exported JSON/TXT reports (official tool is a local CLI/MCP server) |
| **Mem0** | `mem0/index.html` | **Custom static RTL viewer** over `mem0/memories.json` & `mem0/mem0_local.db`, plus live [Mem0 Cloud Dashboard](https://app.mem0.ai/dashboard) (`user_id: math2-repo`) |

## Run the Official Local Dashboards (اجرای داشبورد رسمی روی سیستم و گوشی)

The actual graph file in this repo lives at **`understand-anything/knowledge-graph.json`**. Copy (or symlink) it into `.ua/` before starting the official Understand Anything Vite dashboard:

```bash
mkdir -p /path/to/math2-intel/.ua
cp /path/to/math2-intel/understand-anything/knowledge-graph.json /path/to/math2-intel/.ua/knowledge-graph.json

git clone https://github.com/Egonex-AI/Understand-Anything.git
cd Understand-Anything
pnpm install && pnpm --filter @understand-anything/core build
GRAPH_DIR=/path/to/math2-intel pnpm dev:dashboard
```

- Open the printed tokenized URL (`http://127.0.0.1:5173/?token=...`) in your desktop browser.
- **On a phone** (same Wi-Fi or Tailscale): append `-- --host` (`GRAPH_DIR=/path/to/math2-intel pnpm dev:dashboard -- --host`) and replace `127.0.0.1` with your computer's local IP while keeping `?token=...`.
- **codebase-memory-mcp**: run locally via its CLI/MCP binary; `codebase-memory/index.html` here is a static snapshot of exported JSON/TXT reports.
- **Mem0**: offline files are `mem0/mem0_local.db` & `mem0/memories.json`; live cloud memories are at [app.mem0.ai/dashboard](https://app.mem0.ai/dashboard) (`user_id: math2-repo`).

## External Live References (مراجع زندهٔ بیرونی)

Only publicly working, zero-login references verified live for `tamnd/math2`:

| Site | Link | Verified Live Status |
|---|---|---|
| **DeepWiki** | [deepwiki.com/tamnd/math2](https://deepwiki.com/tamnd/math2) | Indexed (`Last indexed: 19 December 2026`, `35d5da`) |
| **GitDiagram** | [gitdiagram.com/tamnd/math2](https://gitdiagram.com/tamnd/math2) | Live interactive Mermaid architecture diagram |
| **GitMCP** | [gitmcp.io/tamnd/math2](https://gitmcp.io/tamnd/math2) | Live remote MCP documentation server & chat |

## Related Repositories

- Upstream: [`tamnd/math2`](https://github.com/tamnd/math2)
- Clean contribution fork: [`F1uxionF1uent/math2`](https://github.com/F1uxionF1uent/math2)
