# Crypto Paper Trading

A research and validation project for a **spot-only, simulated crypto-trading system**. The first release is limited to one exchange adapter, historical market data, backtesting, and paper execution. This repository is intentionally isolated from other trading projects.

## Safety boundary

The development project does **not** place real orders or use live exchange credentials. Leverage, margin, withdrawals, and live execution are out of scope. Exchange integrations are for permitted market-data access only; simulated execution must not call exchange order endpoints.

Every new run starts in the following state:

- **Runner:** `STOPPED`
- **Mode:** `PAPER`
- **Emergency Stop:** `ON`

Paper Mode and Emergency Stop must remain clearly visible in dashboards and reports and be checked on every runner cycle. Incomplete, ambiguous, stale, or unverifiable state fails closed. Display verified, simulated, and unverified data distinctly; use `N/A` or “No Verified Data” when verification is unavailable.

## Six-week delivery plan

Work is organized as six dependent GitHub issues, one per phase. Each phase must meet its acceptance tests before the next phase is unblocked:

1. **Week 1 — Scope and security contracts:** define the product boundary, threat model, and API/data contracts. Bind every command to owner, environment, strategy version, and correlation ID; reject anonymous or other-user commands; keep order endpoints out of the dependency graph.
2. **Week 2 — Historical data:** build one exchange market-data adapter with UTC timestamps, provenance, complete pagination, historical fees and market rules, and gap/duplicate/staleness detection.
3. **Week 3 — Backtesting and validation:** implement deterministic time-based train/validation/test splits with no look-ahead, realistic simulated costs and fills, and a complete performance report. Keep the test set out of tuning.
4. **Week 4 — Paper-runner lifecycle:** build a server-side simulated runner with durable state, event log, lease/heartbeat, and start/pause/resume/stop controls. Recheck Paper Mode and Emergency Stop every cycle; make no exchange order calls.
5. **Week 5 — Trade intent and Telegram approval:** define immutable, expiring intents and single-use, owner/chat-bound callbacks. Approval may change simulated execution state only; it must never authorize a real order.
6. **Week 6 — Soak, recovery, and release gate:** run at least seven days of replay under the specified fault conditions, complete recovery and audit/alert reviews, and define the UTC daily-loss baseline/reset before using it as a gate.

## Release gates

Keep the project in **HOLD** and do not start the runner if test coverage is incomplete, risk rules are ambiguous, idempotency or recovery is unproven, or stop behavior is untested. Release readiness requires the week-six soak and fault-injection tests to pass, recovery to reconcile state, and all safety controls to remain enforced. Never waive a failed or missing gate to proceed.

**Live trading is not a release mode of this project.** It would be a separate future project and requires fresh, explicit authorization before any live credentials, deployment, or order could be considered. No live credentials, deployment, or real orders are part of this plan.
