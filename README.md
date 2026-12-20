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
