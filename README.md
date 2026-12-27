## Антон Игнатьев · Java Backend Developer

> Удалённо по РФ (МСК) · Ростов-на-Дону (гибрид / офис) · Открыт к предложениям  
> **Telegram:** [@infern_7](https://t.me/infern_7) · **Email:** [antonignat7436@yandex.ru](mailto:antonignat7436@yandex.ru)

**1 год коммерческой разработки** на **Java 21 / 17** и **Spring Boot 3**: микросервисная HRTech-платформа и корпоративный backend MVP с нуля. Проектирую REST API, PostgreSQL, конвейеры Apache Kafka, Docker и CI/CD.

## Ключевые проекты

### [multichannel-message-aggregator](https://github.com/Infern74/multichannel-message-aggregator)
Двухконтурный корпоративный агрегатор Telegram, VK и Dion *(обезличенная публичная версия MVP, опубликована с разрешения)*:
- Модульный монолит (**Spring Modulith**, 10 модулей + **ArchUnit**), 62 REST-пути / 86 операций, PostgreSQL 16 + Flyway
- **Transactional Outbox** (`FOR UPDATE SKIP LOCKED`) → **Apache Kafka**, WebSocket **STOMP** с проверкой ACL на каждое событие
- Шифрование токенов **AES-256-GCM**, приватный **MinIO S3**, локальная LLM (**Ollama** + `Semaphore`), Prometheus / Grafana

### [bank-card-management-system](https://github.com/Infern74/bank-card-management-system)
REST API для управления банковскими картами, переводами и заявками на блокировку:
- Ролевая модель (`ADMIN` / `USER`), **JWT** (HMAC-SHA256) с проверкой активности учётной записи, **AES-256-GCM** и маскирование номеров
- Переводы и отмена за 24 ч с блокировками `PESSIMISTIC_WRITE`, workflow блокировок, **Liquibase**, OpenAPI 3 + Postman, 77 автотестов

## Технологический стек

| Направление | Технологии |
| --- | --- |
| **Backend** | Java 21 / 17 (Virtual Threads, Concurrency), Spring Boot 3, Spring Framework, Spring MVC, Spring Security (JWT, OAuth 2.0), Spring Cloud Gateway, Spring Modulith, Hibernate / JPA, REST API, WebSocket (STOMP), OpenAPI |
| **Данные и очереди** | PostgreSQL, SQL, JDBC, Flyway, Liquibase, Apache Kafka, Redis, RabbitMQ, MinIO (S3) |
| **Тестирование** | JUnit 5, Mockito, Testcontainers, WireMock, ArchUnit |
| **Инфраструктура** | Docker, Docker Compose, Kubernetes, GitLab CI/CD, GitHub Actions, Apache Maven, Gradle, Git, Linux, Nginx, Prometheus, Grafana |
