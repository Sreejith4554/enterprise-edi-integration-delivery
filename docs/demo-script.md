# Seven-minute integration walkthrough

## Prepare a disposable local environment

Use synthetic orders only. In a clean local clone, follow the README setup instructions and generate development credentials with `python scripts/configure.py`. Do not reuse a production database or broker.

```bash
docker compose config --quiet
docker compose up --build -d --wait --wait-timeout 180
python scripts/smoke.py --chaos
```

The smoke harness intentionally interrupts the ERP simulator. Run it only in the isolated demonstration stack. It creates unique orders, observes the failed state, restores the simulator and retries. The script writes `verification-local.json`.

| Time | Show | Evidence |
| --- | --- | --- |
| 0:00-1:00 | Why JSON and EDI converge on a canonical order | [Integration flow](integration-flow.md), [acceptance criteria](../delivery/acceptance-criteria.md) |
| 1:00-2:30 | Successful orders and persisted correlation | Dashboard at the local API; [trace screenshot](images/message-audit-timeline.png) |
| 2:30-4:00 | Validation and duplicate controls | Smoke checks and message timeline |
| 4:00-5:30 | Controlled ERP interruption and recovery | [Recovery screenshot](images/failure-recovery-timeline.png), smoke harness |
| 5:30-6:30 | Operational controls and handover | [Operations](operations.md), [release checklist](../delivery/release-checklist.md) |
| 6:30-7:00 | Evidence and limitations | [CI run](https://github.com/Sreejith4554/enterprise-edi-integration-delivery/actions/runs/50617932282), [verification](verification.md) |

Expected result: both order formats complete, duplicates and invalid orders are rejected, and an ERP outage remains auditable through a controlled retry. The hosted CI passed its full Compose and chaos-smoke steps on 20 December 2026. A fresh local run is not implied by this record.

Stop disposable services with `docker compose down`. Do not use `-v` if you intend to retain local data.

The platform uses an ERP simulator and a limited EDIFACT-like ORDERS subset. It is not a certified EDI network or a production integration.
