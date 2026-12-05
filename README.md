# Rodrigo Cabrera

Backend engineer from Mendoza, Argentina. I build services that keep working when things fail.

Previously at **Mercado Libre**: Mercado Crédito (2022–2024, Java/Python: notifications, credit scoring, Open Finance) and the Messaging team (2024–2026, Java/Go).

**Stack:** Go · Java / Spring Boot · Python · PostgreSQL · Kafka · Docker · OpenTelemetry · Prometheus / Grafana

## Featured project

**[notification-service](https://github.com/CabreraRod/notification-service)** — notification delivery service in Go.
Transactional outbox → Kafka → workers with tiered retries, DLQ and HMAC-signed webhooks.

- Chaos run: 8,987 notifications accepted under 6 injected faults, **0 lost**
- One worker sustains 400/s with p99 end-to-end latency of 80 ms (k6, laptop)
- ADRs, a design spec and a clear "what is *not* guaranteed" section

## Also

- [Oauth2-Keycloak-Exam-Digital-House](https://github.com/CabreraRod/Oauth2-Keycloak-Exam-Digital-House) — Spring microservices with Keycloak / OAuth2

## Contact

[LinkedIn](https://www.linkedin.com/in/rodrigo-cabrera-horn/) · rodricabrera98@gmail.com
