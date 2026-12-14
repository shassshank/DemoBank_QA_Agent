# DemoBank (application under test)

DemoBank is a small fictional banking dashboard: enter a demo session, view checking and savings accounts,
browse and filter transaction history, transfer money between your own accounts, and view a profile. All
records are synthetic and it never connects to a real bank or payment network.

It is the target that the [QA agent](../agent/README.md) audits. The app **contains intentional defects**,
so a successful click is not proof that a requirement passed.

| | |
|---|---|
| [`PRD.md`](PRD.md) | The specification: the expected user-facing behaviour the agent tests against. |
| [`LOCAL_SETUP.md`](LOCAL_SETUP.md) | Run the whole app locally (database, API, frontend). |
| [`frontend/`](frontend/) | React + TypeScript + Vite UI. |
| [`backend/`](backend/) | FastAPI service. |
| [`database/`](database/) | PostgreSQL schema and deterministic seed data (`make reset` restores it). |
