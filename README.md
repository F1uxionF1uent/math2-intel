# math2-intel

Static, zero-token Codebase Intelligence hub for [`tamnd/math2`](https://github.com/tamnd/math2) (pinned to commit `35d5da104`).
All artifacts were extracted from the public repository's non-sharded layer (code, schemas, workflows, Lean/compute modules, manifests, taxonomy, and docs) with no secrets, tokens, or personal credentials.

## Browse Online

Open the GitHub Pages hub: **https://f1uxionf1uent.github.io/math2-intel/**

## Browse Locally (No LLM / No API Key)

```sh
git clone https://github.com/F1uxionF1uent/math2-intel.git && cd math2-intel && python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Contents

| Directory | Tool | Key Files |
|---|---|---|
| `archify/` | Archify | `index.html` (verified 9/9 interactive architecture diagram), `math2.architecture.json` |
| `understand-anything/` | Understand Anything | `index.html` (Persian/bilingual 6-layer dashboard + onboarding tour), `knowledge-graph.json` |
| `graphify/` | Graphify (`0.9.112`) | `graph.html` (interactive AST graph), `GRAPH_REPORT.md`, `graph.json` |
| `codebase-memory/` | `codebase-memory-mcp` (`0.13.0`) | `index.html` (interactive RTL dashboard), `summary.json`, `architecture.txt`, `graph_schema.txt`, `coverage.txt`, `trace_read_register.txt` |
| `mem0/` | Mem0 (local + [Cloud Dashboard](https://app.mem0.ai/dashboard)) | `index.html` (interactive RTL dashboard), `memories.json`, `mem0_local.db` (12 local facts / **16 atomic cloud memories** under `user_id: math2-repo`) |

## Static vs. Official Local Dashboards (داشبوردهای استاتیک در برابر رسمیِ محلی)

| Tool | What Is Hosted Here | Status / Official Dashboard |
|---|---|---|
| **Graphify** | `graphify/graph.html` | **Native static HTML** emitted directly by Graphify |
| **Archify** | `archify/index.html` | **Native static HTML** (9/9 verified) emitted directly by Archify CLI |
| **Understand Anything** | `understand-anything/index.html` | **Custom static RTL export** (the official UI runs as a local Vite dev server, not static, and has no Persian UI yet) |
| **codebase-memory-mcp** | `codebase-memory/index.html` | **Custom static RTL snapshot** of exported JSON/TXT reports (official tool is a local CLI/MCP server) |
| **Mem0** | `mem0/index.html` | **Custom static RTL viewer** over `mem0/memories.json` & `mem0/mem0_local.db`, plus live [Mem0 Cloud Dashboard](https://app.mem0.ai/dashboard) (`user_id: math2-repo`) |
| **Repowise** | External link | Optional local server via `repowise init --yes --no-prose` and `repowise serve`, or hosted at [repowise.dev](https://repowise.dev) |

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
- **Repowise**: optional local dashboard via `repowise init --yes --no-prose` and `repowise serve` (local ports), or hosted [repowise.dev](https://repowise.dev).

## External Live References (مراجع زندهٔ بیرونی)

| Site | Link | Description |
|---|---|---|
| **DeepWiki** | [deepwiki.com/tamnd/math2](https://deepwiki.com/tamnd/math2) | AI-generated repository wiki *(already indexed)* |
| **GitDiagram** | [gitdiagram.com/tamnd/math2](https://gitdiagram.com/tamnd/math2) | Interactive architecture diagram |
| **GitMCP** | [gitmcp.io/tamnd/math2](https://gitmcp.io/tamnd/math2) | Live remote MCP server for the repo |
| **Gitingest** | [gitingest.com/tamnd/math2](https://gitingest.com/tamnd/math2) | Text digest ready for AI chat |
| **uithub** | [uithub.com/tamnd/math2](https://uithub.com/tamnd/math2) | Filterable LLM-ready repo view |
| **Google Code Wiki** | [codewiki.google/github.com/tamnd/math2](https://codewiki.google/github.com/tamnd/math2) | Auto-generated Gemini wiki with architecture/class/sequence diagrams and chat, refreshed on changes |
| **Repowise** | [repowise.dev](https://repowise.dev) · [CLI](https://github.com/repowise-dev/repowise) | Dependency-graph & git-history code index, wiki, health/dead-code/hotspots (offline: `repowise init --yes --no-prose`) |

## Related Repositories

- Upstream: [`tamnd/math2`](https://github.com/tamnd/math2)
- Clean contribution fork: [`F1uxionF1uent/math2`](https://github.com/F1uxionF1uent/math2)
