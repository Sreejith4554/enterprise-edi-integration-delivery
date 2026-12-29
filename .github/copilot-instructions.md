# Integration delivery maintenance instructions

Preserve the canonical order contract, transactional outbox, broker confirmation, correlation IDs, idempotency, generation-aware retries and persisted audit history. Do not replace RabbitMQ or PostgreSQL verification with mocks in the full-stack gate. The downstream ERP is a simulator, not SAP production.

Use requirements.lock and the existing CI workflow, Ruff lint/format, pytest, docker compose config and scripts/smoke.py --chaos within a disposable stack only. Do not delete user volumes. Update acceptance criteria, risk records and operational guidance when contracts or recovery behavior change.
