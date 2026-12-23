# Customer Onboarding & Health Engine

🎥 **[Watch the product demo (4 min 36 sec)](https://youtu.be/JEsjmXLZdqk)**

[![Tests](https://github.com/kartikeyj94-maker/customer-onboarding-engine/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/kartikeyj94-maker/customer-onboarding-engine/actions/workflows/tests.yml)

> **TL;DR for reviewers**
> - **Problem:** manual sales-to-CS handovers delay onboarding and obscure blocked work and contract-value exposure.
> - **Solution:** signed deal events create onboarding plans; explainable health scores, ranked CSM actions and portfolio summaries support intervention.
> - **Proof 1:** personally operated six demo scenes; three fictional accounts, $144k contract value and $36k flagged at risk.
> - **Reliability:** tested concurrent duplicate deliveries and failed writes; checked stalled uploads against a running server.
> - **Verification:** [208 tests passed in standalone CI](https://github.com/kartikeyj94-maker/customer-onboarding-engine/actions/runs/47954628518).
> - **Limits:** AI-assisted local prototype, simulated CRM, deterministic rules; no live deployment or measured customer impact.

[Case study](CASE_STUDY.md) · [Run the demo](DEMO.md) · [Architecture and API](docs/ARCHITECTURE.md) · [Requirements](PRD.md) · [Provenance](PROVENANCE.md)

## Business problem

Closing a deal should trigger customer value delivery, not another manual checklist. This project explores how RevOps can standardise onboarding, surface delivery risks and give CS leaders a consistent portfolio view.

| User | Outcome supported |
|---|---|
| Customer Success manager | Know what to do next and why |
| RevOps / GTM engineer | Translate deal events into repeatable workflows |
| CS leader | Identify overdue work and contract value associated with at-risk onboarding |

## Demonstrated outcome

These figures are from a personally operated demo with **fictional customers**, not a production dashboard or revenue forecast.

| Portfolio metric | Observed demo output |
|---|---:|
| Customers | 3 |
| Total contract value | $144,000 |
| Contract value associated with at-risk onboarding | $36,000 (25%) |
| Average health | 76.67 / 100 |
| Overdue / blocked tasks | 5 / 1 |
| Health distribution | 2 on track, 1 at risk |

At-risk contract value is exposure under illustrative onboarding rules, not predicted churn or expected revenue loss. The [demo script](DEMO.md) reproduces the workflow through Terminal and Swagger UI.

![Illustrative summary of three fictional customer accounts and their portfolio risk metrics](docs/assets/portfolio-illustration.png)

*Illustrative visualisation created from the observed API results, not a built or deployed dashboard. [View the actual portfolio API response](docs/assets/portfolio-summary.png).*

## How it works

```mermaid
flowchart LR
    A[Simulated CRM deal event] --> B[Verify signature and freshness]
    B --> C[Create or return existing customer]
    C --> D[Six-task onboarding plan]
    D --> E[Explainable health and actions]
    E --> F[Portfolio summary]
```

- Signed deal events create a customer and a 14-day onboarding plan; repeated deal IDs return the existing record.
- Health starts at 100 and deducts points for overdue tasks, blockers and missed go-live. An account without a plan is not assessed.
- Recommended actions are ranked by urgency and assigned to the customer owner.
- Completing go-live removes the critical missed-go-live escalation without hiding other overdue work.

## Engineering decisions worth reviewing

| Failure mode | Design and evidence |
|---|---|
| Duplicate events or overlapping writes | One in-process lock serialises read-modify-write operations; concurrent duplicate events are regression-tested. |
| Storage failure | Write a temporary file, atomically replace the destination, then publish the new in-memory state; failure tests check existing records survive. |
| Forged, expired or stalled requests | Verify raw-body HMAC and timestamp; bound body reading by remaining freshness time. A running-server experiment confirmed rejection of a stalled request. |

Original automated review raised 14 threads (six serious, eight warnings); all resolved, with 13 explicit fix confirmations and scripted verification of the demo-safety finding. See the [case study](CASE_STUDY.md), original [PR #9](https://github.com/kartikeyj94-maker/builder-track-2027/pull/9) and [PR #10](https://github.com/kartikeyj94-maker/builder-track-2027/pull/10).

## Illustrative commercial sizing

Assume 20 onboardings a month and 30 minutes of manual setup per account. Eliminating all that setup would free up **10 hours/month**; at 80% automation, **8 hours/month**. This is a hypothetical gross time-saving estimate, excluding implementation, maintenance and exception handling. A pilot would measure actual setup time and time-to-first-value.

## Run locally

Python 3.13, from the repository root:

```bash
git clone https://github.com/kartikeyj94-maker/customer-onboarding-engine.git
cd customer-onboarding-engine
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -q
```

For a safe, empty-data walkthrough, follow [DEMO.md](DEMO.md). It runs Uvicorn from a disposable application copy, leaving existing customer records untouched. Swagger is available at `http://127.0.0.1:8000/docs` while the server runs. The webhook requires an exported shared secret; the app does not automatically load .env files.

### Working API interface

![Swagger UI showing the ten FastAPI endpoints](docs/assets/swagger-api.png)

*Actual local Swagger interface. The application exposes an API, not a custom customer-facing frontend.*

## Verification

[Standalone CI](https://github.com/kartikeyj94-maker/customer-onboarding-engine/actions/runs/47941597786): 208 Python tests (201 service + 7 supporting), two non-blocking dependency warnings. The original repository's 236 Python tests include other projects.

```bash
python -m pytest tests -q
python -m pytest tests/test_api.py -k webhook -q
```

Ten REST endpoints are documented in the [technical reference](docs/ARCHITECTURE.md). Original development history and import checksums: [PROVENANCE.md](PROVENANCE.md).

## Limitations and development approach

Built with Claude Code under Kartikey Jain's direction, with automated review and a personally operated demo. This demonstrates AI-assisted delivery, not independently authored code or independent coding proficiency.

Local single-process JSON storage; only the webhook is authenticated. No live CRM, LLM, production deployment, calibrated scoring or actual customer outcomes. Before production: database durability, full authentication, request limits, secret rotation, monitoring and real-world validation. See [technical limitations](docs/ARCHITECTURE.md#14-known-limitations-and-future-improvements).

[MIT licence](LICENSE) · [Author profile](https://github.com/kartikeyj94-maker)
