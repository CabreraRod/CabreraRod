# Rodrigo Cabrera

Backend engineer from Mendoza, Argentina. I build services that keep working when things fail.

Previously at **Mercado Libre** (2021–2025): Mercado Crédito (Java/Python: notifications, credit scoring, Open Finance), then Messaging (Java/Go).

**Stack:** Go · Java / Spring Boot · Python · PostgreSQL · Kafka · Docker · OpenTelemetry · Prometheus / Grafana

## Featured projects

**[notification-service](https://github.com/CabreraRod/notification-service)** — notification delivery service in Go.
Transactional outbox → Kafka → workers with tiered retries, DLQ and HMAC-signed webhooks.

- Chaos run: 8,987 notifications accepted under 6 injected faults, **0 lost**
- One worker sustains 400/s with p99 end-to-end latency of 80 ms (k6, laptop)

**[Mi Situación](https://github.com/CabreraRod/borratusdeudas)** — helps people in Argentina understand their debts and plan a way out. Go backend, [live](https://mi-situacion.vercel.app).

- Circuit breaker, retries with jitter and stale-while-error cache around the central bank API
- Privacy by design: no login, no database, tax IDs never logged
- 87% backend coverage, with property-based tests on the financial math

**[rag-papers-lab](https://github.com/CabreraRod/rag-papers-lab)** — bilingual search over 38 RAG papers, in Python.
BM25, rank fusion and evaluation metrics from scratch; five variants compared with confidence intervals.

## Also

- [TryMars](https://github.com/CabreraRod/TryMars) — Mars colony strategy game on a deterministic TypeScript engine
- [living-planet](https://github.com/CabreraRod/living-planet) — planet simulation in plain JavaScript, with exact replay

## Contact

[LinkedIn](https://www.linkedin.com/in/rodrigo-cabrera-horn/) · rodricabrera98@gmail.com
