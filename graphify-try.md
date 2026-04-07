# Graphify — To Try

**Repo:** [safishamsi/graphify](https://github.com/safishamsi/graphify)

## What It Is

AI-powered knowledge graph builder that transforms folders of code, documentation, PDFs, and images into interactive, queryable knowledge graphs. Designed as a skill for AI coding assistants (Claude Code, Codex, OpenCode, OpenClaw).

## Key Features

- **Multimodal processing** — handles code, PDFs, markdown, screenshots, diagrams, images
- **Dual-pass extraction** — deterministic AST parsing (tree-sitter) + parallel LLM subagents for semantic analysis
- **Transparency** — relationships tagged as EXTRACTED, INFERRED (with confidence), or AMBIGUOUS
- **Graph-native clustering** — Leiden community detection (graspologic), no embeddings needed
- **Interactive outputs** — HTML visualization with search/filter, JSON for querying, markdown reports
- **Token efficient** — claims 71.5x fewer tokens per query vs reading raw files
- **Auto-sync** — watches for file changes, rebuilds graph incrementally
- **Git hooks** — automatic graph updates on commit and branch switch

## Tech Stack

NetworkX, Leiden (graspologic), tree-sitter, vis.js. Semantic extraction via Claude or GPT-4. Runs locally — no server or Neo4j required.

## Install

```bash
pip install graphifyy && graphify install
```

## Usage

```bash
/graphify .                     # build graph for current directory
/graphify ./folder --update     # incrementally update existing graph
/graphify query "your question" # query the knowledge graph
```

## Notes

- Similar space to [GitNexus](https://github.com/abhigyanpatwari/GitNexus) but different approach (knowledge graph skill vs MCP-based indexer)
- Worth testing on a real project to compare codebase understanding quality
