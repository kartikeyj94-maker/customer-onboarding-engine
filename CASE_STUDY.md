# Case study: Customer Onboarding & Health Engine

> **Reviewer summary:** A post-sales workflow prototype that turns simulated CRM deal events into onboarding plans and actionable risk signals. The author personally operated six demo scenes; concurrency, failed persistence and stalled-upload handling were tested. AI-assisted, fictional data, no production usage.

[Product overview](README.md) · [Technical reference](docs/ARCHITECTURE.md) · [Requirements](PRD.md) · [Demo](DEMO.md)

## Problem and product judgment

Sales-to-CS handovers can depend on manual setup, inconsistent milestones and reactive escalation. A CSM needs a clear action queue; a CS leader needs visibility into stuck onboarding and associated contract value. These are problem hypotheses informed by commercial experience, not validated customer interviews.

The prototype prioritises consistent handoffs and explainability over a sophisticated model. A deterministic score is easier to inspect, test and challenge than an uncalibrated AI prediction.

## Workflow and outcome

```mermaid
flowchart LR
    A[Deal closed] --> B[Authenticated event]
    B --> C[Customer and plan]
    C --> D[Task updates]
    D --> E[Health and next actions]
    E --> F[Portfolio intelligence]
```

| Demonstration scene | Observed result |
|---|---|
| Empty portfolio | Healthy service, zero customers |
| Invalid signature, valid event, retry | HTTP 401, 201, 200; no duplicate on retry |
| Slipped onboarding | Health 15, critical missed-go-live escalation |
| Complete go-live | Health 50; escalation removed; five overdue tasks remain |
| Block task and add third customer | Three accounts, $144k total contract value, $36k at risk, health average 76.67 |
| API exploration | Swagger loads, portfolio response and webhook contract visible |

All accounts are fictional. At-risk value is not an estimate of actual churn or lost revenue. Final demo: five overdue tasks, one blocked task and zero missed go-lives. See [DEMO.md](DEMO.md).

### Actual product evidence

![Live portfolio summary JSON for three fictional accounts](docs/assets/portfolio-summary.png)

*Standalone demo on port 8001, captured 8 December 2026; the portfolio contains fictional records only.*

![Webhook demonstration showing unsigned rejection, signed creation and idempotent replay](docs/assets/webhook-reliability.png)

*Separate empty standalone demo on port 8002: HTTP 401, 201 and 200, with exactly one customer after replay. This is observed terminal output, not a mocked response.*

## Engineering trade-offs

### Idempotency and concurrency

A repeated deal event must not duplicate a customer or overwrite subsequent onboarding progress. Authentication precedes JSON parsing; duplicate check and creation occur under the same in-process lock. Concurrent duplicate-delivery tests exercise this invariant.

### Persistence failure

Writing directly to the existing JSON file can corrupt it if serialisation fails midway. The implementation writes a temporary file, replaces the destination atomically and publishes the in-memory update only after saving succeeds. Failure tests cover preserved prior state. This is atomic visibility, not guaranteed crash durability or multi-process safety.

### Bounded webhook intake

A timestamp checked only at request arrival is insufficient if a body arrives slowly. The implementation checks freshness before reading and after signature verification, bounds the body read by the remaining window and handles cancellation. In a source-sprint running-server experiment, a stalled request received 401 after roughly three seconds with the fix; the unfixed request had no response after 12 seconds. This is a targeted experiment, not a throughput benchmark or proof against denial of service.

### Business semantics

An overdue internal task should not imply that an already-live customer missed go-live. The corrected rule distinguishes completion of the go-live milestone from outstanding work. Regression tests cover the distinction; the demo shows the escalation disappear while overdue work remains.

## Delivery and verification

Original development PRs [#9](https://github.com/kartikeyj94-maker/builder-track-2027/pull/9) and [#10](https://github.com/kartikeyj94-maker/builder-track-2027/pull/10) had 14 automated review threads (six serious, eight warnings), all resolved. Thirteen fixes were explicitly confirmed by the review bot; demo-safety remediation was checked through scripted scenarios.

The standalone import preserved all 19 application, test and configuration files plus the licence byte-for-byte. [Import PR #1](https://github.com/kartikeyj94-maker/customer-onboarding-engine/pull/1) and [standalone CI](https://github.com/kartikeyj94-maker/customer-onboarding-engine/actions/runs/47941597786) passed. The suite contains 208 tests, including 201 service tests, and two dependency deprecation warnings. Test count alone is not a measure of quality; the failure scenarios above are the relevant evidence.

## Hypothetical business case

| Assumption | Illustrative value |
|---|---:|
| Onboardings per month | 20 |
| Manual setup per onboarding | 30 minutes |
| Maximum gross setup time eliminated | 10 hours/month |
| At 80% elimination | 8 hours/month (96 hours/year) |

No saving has been measured. A pilot would compare manual setup time, time-to-first-value, missed milestones and intervention quality, including maintenance and exception costs. See [proposed success metrics](PRD.md#13-proposed-product-success-metrics).

## Scope and next decisions

Local single-process FastAPI prototype. Scoring weights are illustrative; only the simulated CRM webhook is authenticated. No live CRM or LLM integration, historical trends, production deployment or real customer outcomes.

Production priorities: durable database, full access control, body limits and secret rotation, followed by a real CRM sandbox and validation with CS teams. Proposed, not implemented.

## Development approach

Kartikey Jain directed an AI-assisted implementation with Claude Code, reviewed requirements and changes, and personally operated the full demo. Code and tests are AI-assisted; independent coding proficiency is not established by this project. Automated review is not a human security audit.

## Evidence and deeper reading

- [Architecture and API reference](docs/ARCHITECTURE.md)
- [Retrospective requirements and traceability](PRD.md)
- [Reproducible demo](DEMO.md)
- [Source history and import provenance](PROVENANCE.md)
