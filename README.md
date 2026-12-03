# Operation Ground Truth

**Two repos. One loop. No guesses.**

| Repo | What it is | Status |
|---|---|---|
| [**groundwork**](https://github.com/Polifemu/groundwork) | One MCP endpoint for code, memory, facts and documents. The public distribution of `kn`. | pre-alpha, working locally |
| [**flowprint**](https://github.com/Polifemu/flowprint) | From a business process to a Petri net to a defensible AI automation plan. | pre-alpha, invoice case end-to-end |

## The loop

```
GROUNDWORK (the harness)                    FLOWPRINT (the application)
┌──────────────────────────────┐            ┌──────────────────────────────┐
│ one MCP endpoint             │            │ 1. collect SOP / BPMN / log  │
│ code graph · memory · facts  │◄── tools ──│ 2. reconstruct Petri net     │
│ documents · refresh          │            │ 3. analyze / simulate        │
│ installer · doctor           │            │ 4. AI Intervention Score     │
└──────────────────────────────┘            │ 5. report + plan             │
                                            └──────────────────────────────┘
```

- **Groundwork** is the *how*: one contract for every agent (OpenCode, Claude
  Code, Codex, Cursor, Hermes), with citations and explicit degradation.
- **Flowprint** is the *what*: it turns a process into a model, measures the
  bottlenecks, scores each activity and simulates the plan before you commit.
- Together: a consultant who brings the platform, not a prompt.

## What works today

**Groundwork**

- `kn_mcp.py`: 19 core MCP tools (+4 optional code-graph extras); code graph, memory, documents, facts, meta tools.
- `docs_index.py`: PDF/Office/Markdown/TeX ingestion, Postgres + pgvector,
  `path:page` citations, OCR queue.
- `kn`: CLI for `mcp`, `install`, `doctor`, `status`, `docs`, `refresh`.
- `scripts/bootstrap.sh`: one command for venv + Graphify + Postgres + facts + sample KB + sample code graph.
- `scripts/install.sh`: venv + MCP + `docs.json` + `kn.env`.
- `scripts/selftest.sh`: fresh-clone proof (install → Postgres → index → search → tests).
- Code graph via **Graphify** (public); memory via Graphicle or the `memory/`
  Markdown fallback; facts optional.
- `REPRODUCIBILITY.md`: what works on a bare machine, what is still optional.
- Contract tests, sample KB, sample repo.

**Flowprint**

- `invoice-approval` case: 40 synthetic cases, 284 events.
- Finds the approval bottleneck (4.05 days on a 6.54-day cycle).
- Ranks extraction first by AI value, but shows it is not the cycle-time lever.
- What-if: extraction 6.48 d, approval routing 4.52 d, both 4.46 d.
- Outputs: report, metrics, recommendations, PNML, Mermaid process map.
- Tests for the golden numbers.

## The finding that matters

The best AI use case is not automatically the biggest cycle-time lever.
In the invoice case, extraction is the right place for AI, but the 4-day wait is
an approval-routing problem. A model cannot fix a queue; process design can.
Flowprint makes that distinction measurable instead of rhetorical.

## Roadmap

- [ ] `groundwork`: one-command profile for Graphify + Postgres + docs.
- [ ] `groundwork`: `kn selftest` with a fixture repo and KB, no external services.
- [ ] `groundwork`: HTTP transport with per-agent tokens (sandboxed agents).
- [ ] `flowprint`: workflow-net discovery from the event log + `petrinet-lab` simulation.
- [ ] `flowprint`: BPMN import and a second case (customer onboarding).
- [ ] `flowprint`: Groundwork integration: assessment as an agent workflow.

## License

MIT for both projects. External tools keep their own licenses (Graphify
Apache-2.0, Graphicle optional, Neo4j Community GPLv3).
