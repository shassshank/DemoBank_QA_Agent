# DemoBank QA Agent

<p align="center">
  <img src="assets/hero.svg" width="100%" alt="DemoBank QA Agent runs 41 browser scenarios against a PRD; failing probes become confirmed defects (TRF-006, TRF-008, HIS-007, HIS-009), each re-run and reviewed. Reference run: 47 passed, 4 failed, 3 unverified of 54 requirements.">
</p>

An autonomous QA agent that reads a product spec, tests a live web application against it in a real browser,
and reports which requirements pass, which fail, and which it could not verify, with evidence for each.

Give it a PRD and a URL. It answers one question: **does the application behave the way its specification
says it should?**

<p>
  <a href="https://shassshank.github.io/DemoBank_QA_Agent/agent/video.html"><b>▶ Watch the walkthrough (3:28)</b></a>
  &nbsp;·&nbsp;
  <a href="https://shassshank.github.io/DemoBank_QA_Agent/agent/reports/local-2026-10-21/report.html"><b>Open a sample audit report</b></a>
  &nbsp;·&nbsp;
  <a href="agent/README.md"><b>Architecture deep dive</b></a>
</p>

```bash
uv run qa-agent run --prd ../demobank/PRD.md --url http://localhost:5173
```

## Highlights

- **A successful click is not a pass.** Verdicts come from deterministic oracles that compare what the spec
  requires with recorded facts: balances before and after, new transaction rows by id, API responses, the
  message on screen.
- **Models interpret, code decides.** One cached LLM call turns the PRD into atomic requirements. Money
  arithmetic, filter correctness, masking and duplicate-request checks are plain Python. Small semantic
  questions go to a typed-judgment model that returns probabilities, not prose.
- **Uncertain means unverified.** A failure is reported only if it reproduces on a re-run *and* a review
  confirms it violates that specific requirement. Anything else is `unverified`, with a reason.
- **No answer key.** The agent never reads the target's source and knows nothing about its defects. Expected
  behaviour comes from the PRD alone.
- **Resilient by design.** Semantic locators, self-healing when controls move or get renamed, no fixed
  sleeps, and a `--chaos` mode that perturbs its own browser to show the verdicts do not change.
- **Cheap to run.** About **$0.17** for a full audit from a cold cache and **$0.04** on a re-run.

## Results

Reference run against DemoBank on a freshly seeded database:

| Requirements | Passed | Failed | Unverified | Scenarios | Cost (cold / billed) |
|---:|---:|---:|---:|---:|---:|
| 54 | **47** | **4** | 3 | 41 / 41 | $0.17 / $0.037 |

Defects found, each reproduced on a second run and confirmed by review:

| Requirement | What the agent observed |
|---|---|
| Invalid amounts rejected | Zero and negative transfer amounts were accepted: HTTP 201, a new transaction and "Transfer complete". |
| Over-balance transfer rejected | A transfer of balance + $0.01 was accepted and left the account at −$0.01. |
| Date-range filter / inclusive boundaries | Ranges drop transactions on their end date; a single-day range returned nothing. |

On a separate evaluation harness that injects known defects into copies of the app, the agent's reported
failures had **0.97 precision** and **zero false failures** on a defect-free build. Details in
[`agent/README.md#results`](agent/README.md#results).

## How it works

```mermaid
flowchart LR
    PRD[PRD] --> I[Interpret<br/>requirements]
    URL[Target URL] --> P[Probe<br/>41 browser scenarios]
    P --> V[Verify<br/>deterministic oracles]
    I --> L[Link checks<br/>to requirements]
    V --> L
    L --> J[Judge wording]
    J --> C[Confirm<br/>re-run failures]
    C --> R[Review]
    R --> REP[Report<br/>HTML · Markdown · JSON]
```

1. **Interpret.** The PRD is split into atomic, verifiable requirements, each quoting the spec verbatim.
2. **Probe.** Playwright runs normal, negative and edge-case scenarios covering session, accounts, transfers,
   history filters, profile and layout. It records every step, screenshot and API call.
3. **Verify.** Oracles turn observations into checks with expected and observed values.
4. **Link, judge, confirm, review.** Checks are matched to requirements, wording rules ("clear message") are
   judged on the exact visible text, and every failure is re-run and reviewed before it counts.
5. **Report.** A single self-contained HTML page with verdicts, reproduction steps, evidence and cost.

The full pipeline, verdict rules and thresholds are in the [agent README](agent/README.md#how-it-works).

## Quick start

**Requirements:** Python 3.12+, [uv](https://docs.astral.sh/uv/), Docker, Node.js 20+, a Gemini API key and a
TypeSafe API key.

**1. Start the target app** (database, API and frontend), following
[`demobank/LOCAL_SETUP.md`](demobank/LOCAL_SETUP.md). It ends up on <http://localhost:5173>.

**2. Set up and run the agent:**

```bash
cd agent
uv sync --extra dev
uv run playwright install chromium
cp .env.example .env               # add GEMINI_API_KEY and TYPESAFE_API_KEY
uv run qa-agent doctor             # checks keys, model access and that the target is reachable
uv run qa-agent run --prd ../demobank/PRD.md --url http://localhost:5173
```

Open `runs/<timestamp>/report.html`. Run the offline test suite with `uv run pytest`.

## Repository layout

```text
.
├── assets/           README hero image
├── agent/            the QA agent (Python, Playwright)
│   ├── qa_agent/     interpret → probe → verify → verdict → report
│   ├── eval/         injected-defect evaluation harness
│   ├── tests/        offline test suite
│   └── reports/      exported audit report from the reference run
└── demobank/         DemoBank, the application under test
    ├── PRD.md        the specification the agent tests against
    ├── frontend/     React + TypeScript + Vite
    ├── backend/      FastAPI
    └── database/     PostgreSQL schema and seed data
```

## Tech stack

Python 3.12 · Playwright · Pydantic · Google Gemini (requirement extraction and fallback decisions) ·
TypeSafe Jev (typed judgments for linking, wording and review) · uv · pytest

## Safety

DemoBank is a fictional banking app with synthetic data only; it never connects to real banks or payment
networks. The agent uses only the app's own **Enter Demo** flow and the requests the app itself makes, does
no load testing, and restores any balances it changes.

## Acknowledgements

The DemoBank target application and its PRD were originally provided as a QA challenge target; the agent in
[`agent/`](agent/) is my own work.
