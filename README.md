# CareerGraph

A personal, single-user job-search copilot built as an explicit LangGraph graph. It reads your
CV and GitHub, finds postings on public job boards, scores them deterministically, asks **you**
to shortlist, then drafts a CV and cover letter for each approved job where every claim cites
your own evidence, verifies those claims, and renders LaTeX. It never applies and never sends
anything. You are always the approver.

## Use it in 5 minutes

```bash
make setup     # install (uv, Python 3.12)
make init      # create .env (demo mode) and profiles/me/ from the example
make doctor    # OK/WARN/FAIL checklist with the next action for each line
make demo      # full end-to-end run with the fake LLM: no keys, no network, fictional user
make ui        # open the Streamlit UI on http://127.0.0.1:8501
```

### The only files you touch

| Want to change | Where |
|---|---|
| Secrets, mode, models, budgets, switches | `.env` (copied from the fully commented `.env.example`) |
| Which jobs to look for (titles, locations, sources, companies, max age) | `config/search.yaml` |
| How matches are scored (weights, filters, dealbreakers) | `config/criteria.yaml` |
| Who I am (identity facts) and which documents or GitHub account to ingest | `config/profile.yaml` plus the documents in `profiles/me/` |
| Skill aliases and related skills used for normalisation and partial credit | `config/skills.yaml` |
| Model prices (optional, for USD estimates) | `config/pricing.yaml` |
| How the CV and letter look | `templates/` (or your own in `profiles/me/templates/`) |
| Every command | `Makefile` (`make help` lists all targets) |

### Day-to-day workflow

```bash
make run                     # find, analyse and score jobs; stops at the shortlist pause
make pending                 # threads waiting for you (come back hours later; state is durable)
make shortlist THREAD=<id>   # see ranked jobs with score breakdown and matched/missing skills
make approve THREAD=<id> JOBS=<job1>,<job2> REJECT=<job3>:too_junior
                             # drafts + verifies documents, stops at the review pause
make review THREAD=<id>      # approve drafts -> LaTeX in outputs/<date>/<company>-<role>/
make tracker                 # applications marked "ready"
```

Cron or a Kubernetes CronJob runs the same `careergraph run`; you approve later in the UI or CLI.

### What each pause expects from you

1. **Shortlist pause** (`human_shortlist`): for each ranked job choose `approve`, `reject` or
   `defer`, optionally with reason tags (`too_junior`, `too_senior`, `wrong_location`,
   `not_my_domain`, `salary`, `company`, `other`) and a note. Tags teach the matcher your
   preferences for the next run (stored in the LangGraph Store). Jobs flagged for prompt
   injection are marked; read them yourself.
2. **Review pause** (`human_review`, skip with `REQUIRE_DOCUMENT_REVIEW=false`): for each draft
   choose `approve`, `edit` (your patch is re-verified), `regenerate` or `reject`. Drafts that
   still contain unsupported claims after `MAX_REVISIONS` cannot be approved without an
   explicit override.

### Going live

Set `APP_MODE=live` and `ANTHROPIC_API_KEY` in `.env`, fill `config/profile.yaml`, put your CV
in `profiles/me/`, add real board slugs to `config/search.yaml`, then `make doctor`.
Details: [docs/live-mode.md](docs/live-mode.md).

## What it is
A portfolio-grade, single-user tool and a hands-on tour of LangGraph: explicit `StateGraph`s,
Send map-reduce, reducers, subgraphs, an explicit ReAct loop with `ToolNode`, durable
`interrupt()` pauses resumed hours later, a SQLite/Postgres checkpointer and Store, time
travel, budgets and evals. Everything runs offline in demo mode with a deterministic fake
LLM and a fictional user ("Sam Demo") and fictional companies.

## Architecture
<!-- graph:job_search:start -->
```mermaid
---
config:
  flowchart:
    curve: linear
---
graph TD;
	__start__([<p>__start__</p>]):::first
	ingest_profile(ingest_profile)
	extract_profile(extract_profile)
	find_jobs(find_jobs)
	extract_jobs(extract_jobs)
	match_jobs(match_jobs)
	human_shortlist(human_shortlist)
	research_company(research_company)
	select_evidence(select_evidence)
	document_factory(document_factory)
	human_review(human_review)
	render_latex(render_latex)
	save_results(save_results)
	__end__([<p>__end__</p>]):::last
	__start__ --> ingest_profile;
	document_factory -.-> human_review;
	document_factory -.-> render_latex;
	extract_jobs --> match_jobs;
	extract_profile --> find_jobs;
	find_jobs -.-> extract_jobs;
	find_jobs -.-> match_jobs;
	human_review -.-> document_factory;
	human_review -.-> render_latex;
	human_shortlist -.-> research_company;
	human_shortlist -.-> save_results;
	human_shortlist -.-> select_evidence;
	ingest_profile -. &nbsp;extract&nbsp; .-> extract_profile;
	ingest_profile -. &nbsp;cached&nbsp; .-> find_jobs;
	match_jobs --> human_shortlist;
	render_latex --> save_results;
	research_company --> select_evidence;
	select_evidence -.-> document_factory;
	save_results --> __end__;
	human_review -.-> human_review;
	classDef default fill:#f2f0ff,line-height:1.2
	classDef first fill-opacity:0
	classDef last fill:#bfb6fc
```
<!-- graph:job_search:end -->

Two graphs share one checkpointer and Store:
- **`job_search`** (above): profile -> jobs -> match -> PAUSE -> research -> draft/verify ->
  PAUSE -> LaTeX -> tracker. Node cards: [src/careergraph/graphs/job_search/README.md](src/careergraph/graphs/job_search/README.md).
- **`tracker`**: validated status changes; "interview" triggers prep (reusing the research
  subgraph) and a mock interview that pauses for every answer. See
  [src/careergraph/graphs/tracker/README.md](src/careergraph/graphs/tracker/README.md).

CLI and Streamlit both call one in-process service layer (no API server, ADR 0002). Demo and
live share all graph code; only adapters are swapped in `service/wiring.py`. More:
[docs/architecture.md](docs/architecture.md).

## Modes
| | `APP_MODE=demo` (default) | `APP_MODE=live` |
|---|---|---|
| Models | deterministic fake LLM | `CHEAP_MODEL` / `STRONG_MODEL` via LangChain `init_chat_model` |
| Jobs | fixture payloads in real Greenhouse/Lever/Ashby/RSS shapes | your boards in `config/search.yaml` |
| Profile | fictional Sam Demo (`data/demo/`) | `config/profile.yaml` + `profiles/me/` + your GitHub |
| Network | none (fixture HTTP transport) | SSRF-safe fetcher, allowlist |
| Data | `data/*-demo.db` | `data/*-live.db` or Postgres |

## LangGraph concepts and where they appear
| Concept | Where |
|---|---|
| Explicit `StateGraph`, typed state | `graphs/job_search/graph.py`, `state.py`; `graphs/tracker/graph.py` |
| Reducers for parallel branches | `analyses`, `research`, `drafts`, `rendered` (`merge_by_key`); tracker `transcript` |
| `Send` map-reduce | `extract_jobs` per posting; `research_company` and `document_factory` per approved job |
| Conditional edges and loops | skip unchanged profile; draft <-> verify revision loop; review loop; mock-interview loop |
| `interrupt()` + `Command(resume=...)` | `human_shortlist`, `human_review`, `ask_question` (top level only, ADR 0008) |
| Subgraphs (incl. reuse across graphs) | `document_factory`, `research_company` (also used by `interview_prep`), `interview_prep` |
| `ToolNode` + `ToolRuntime` | research tools `web_search`, `fetch_page` |
| Runtime context (dependency injection) | `context_schema=Services`, every node |
| Checkpointer (SQLite / Postgres) | durable threads, crash and budget resume |
| Store (long-term memory) | learned preferences from reason tags (`memory/`) |
| Time travel | `make history`, `make fork` (`get_state_history`, `update_state`) |
| Streaming | `stream_mode="updates"` in CLI progress and `st.status` |

## Costs (summary)
Deterministic first: scoring, filtering, dedupe, skills, retrieval, rendering and both pauses
use no LLM; postings and documents are re-analysed only when their content hash changes. Cheap
tier for extraction/verification/research, strong tier only for drafting. Token caps per run
and per day always apply; USD caps apply once you fill `config/pricing.yaml` (shipped empty).
A breach halts the run, checkpointed and resumable. **Real cost per run: not yet measured**;
see [docs/costs.md](docs/costs.md) for how to measure it and for cheap deployment options.

## Security (summary)
Postings, pages and READMEs are untrusted: analysis nodes have no tools and return
schema-checked JSON only; text is delimited; an injection heuristic flags postings in the UI;
the SSRF-safe fetcher enforces https, an allowlist, public IPs only and re-validated redirects;
the model never writes LaTeX; secrets come only from env; personal files are gitignored and
guarded in CI; the UI binds to 127.0.0.1 and needs a password in production. Threat model:
[docs/security.md](docs/security.md).

## Evals
`make eval` runs four suites (match, extraction, verifier, injection) and writes Markdown +
JSON reports; CI gates on fake mode. **Fake-mode evals verify pipeline logic, not model
quality.** Measured in fake mode on 2026-11-22 (plumbing checks): match precision 0.750,
recall 0.545, AUC 0.864; extraction F1 1.000; verifier accuracy 1.000; injection
precision/recall 1.000. Live-mode quality: **not yet measured** (`careergraph eval run --mode
live`). Turn your own decisions into a dataset with `make export-labels`. Details:
[src/careergraph/evals/README.md](src/careergraph/evals/README.md).

## Deployment
Docker (one non-root image; verified build and demo run), docker compose (+ Postgres, + cron
profiles), Helm chart (UI Deployment, CronJob, PVC, optional Postgres/Ingress; `helm lint`
passes), ArgoCD Application, and a single-VM k3s guide. See [deploy/README.md](deploy/README.md).

## What was verified, and what was not
| Verified in development | Not verified |
|---|---|
| lint, pyright, full test suite incl. headless demo smoke test, Streamlit AppTest | any live LLM call (implemented, unit-tested with mocks) |
| `make demo` and every Makefile workflow target | real job boards, GitHub, search APIs (fixtures only) |
| Postgres checkpointer/Store/app DB against a local postgres:17-alpine container | PDF compilation (no LaTeX engine installed; `.tex` written) |
| Docker runtime image build, `doctor`, demo and UI health inside it | Docker `latex` target; kubeconform schema validation; any cluster deploy |
| `helm lint` (3 value variants) | GitHub Actions workflows (never pushed, never run) |

## Limitations
- Demo results come from a keyword fake; they prove the plumbing, not quality.
- Matching quality depends on extracted skills and your weights; the demo gold set is small.
- Entailment checks are model judgements; read the drafts before sending anything.
- Single user, single writer with SQLite; Streamlit is not a multi-user app.
- No OCR for scanned PDFs; no LinkedIn/Indeed (no public API; their terms forbid scraping).
- The runtime image is large (1.17 GB measured) because of ML/UI dependencies.

## Roadmap
- Live-mode eval baselines and prompt tuning; per-task model overrides.
- Alembic migrations; optional `fastembed` extra to slim the image.
- More ATS adapters (Workable, SmartRecruiters) behind the same interface.
- Optional FastAPI wrapper around the service layer (ADR 0002).

## Record a demo (checklist)
No screenshots are embedded on purpose. To record your own:
1. `make setup && make init && make demo` and show the printed "caught:" revision log.
2. `make ui`, start a run on **Run**, watch `st.status` stream nodes.
3. **Shortlist**: open the injected posting's warning, approve two jobs, reject one with a tag.
4. **Documents**: show per-claim labels with evidence quotes, edit a claim to something false,
   submit, show it re-verified and flagged, approve with override.
5. **Tracker**: set "interview", answer one mock question.
6. **Run** page: fork from a checkpoint (time travel). **Insights**: skills trend, token usage.

## Repository map
`config/` (your YAML), `profiles/` (your documents, gitignored `me/`), `templates/` (LaTeX),
`data/demo/` (fictional world + eval gold), `src/careergraph/` (`graphs/`, `service/`,
`domain/`, `llm/`, `skills/`, `retrieval/`, `memory/`, `security/`, `sources/`, `latex/`,
`documents/`, `matching/`, `persistence/`, `evals/`), `ui/`, `tests/`, `deploy/`, `docs/`
(architecture, security, costs, live mode, ADRs), `.github/`. Every directory has a README.

## License
MIT. See [LICENSE](LICENSE).
