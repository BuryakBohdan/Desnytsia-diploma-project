# РОЗДІЛ 2. ПРОЄКТУВАННЯ АРХІТЕКТУРИ СИСТЕМИ

## 2.1. Контекстне та контейнерне моделювання системи (C4 Model)

### <a id="diagram-level1"></a>C4 Level 1: System Context Diagram

```mermaid
C4Context
    title Діаграма системного контексту (C4 Level 1) — Система «Десниця»

    Person(admin, "Адміністратор", "Оператор підтримки, який ініціює сесію та керує віддаленим пристроєм.")
    Person(user, "Кінцевий користувач", "Власник Android-пристрою з низьким рівнем цифрової грамотності.")

    System(desnytsia, "Система «Десниця»", "Розподілена платформа віддаленого адміністрування Android із P2P-потоком та аварійними SMS-тригерами.")

    System_Ext(sms_gateway, "SMS Gateway / Mobile Network", "Зовнішній телекомунікаційний шлюз для доставки зашифрованих SMS-тригерів.")
    System_Ext(oidc_provider, "OAuth 2.0 / OIDC Provider", "Зовнішній провайдер ідентифікації та видачі JWT-токенів.")

    Rel(admin, desnytsia, "Керує пристроєм, переглядає трансляцію екрана", "HTTPS / WSS / WebRTC")
    Rel(user, desnytsia, "Надає дозволи Accessibility та MediaProjection", "Android UI")
    Rel(desnytsia, sms_gateway, "Надсилає та перехоплює аварійні тригери відновлення", "SMPP / HTTPS API")
    Rel(desnytsia, oidc_provider, "Автентифікує операторів та валідує токени", "HTTPS / OIDC")
```

### <a id="diagram-level2"></a>C4 Level 2: Container Diagram

```mermaid
C4Container
    title Контейнерна діаграма (C4 Level 2) — Система «Десниця»

    Person(admin, "Адміністратор", "Оператор підтримки")
    Person(user, "Кінцевий користувач", "Власник Android-пристрою")

    System_Ext(sms_gateway, "SMS Gateway", "Телекомунікаційний шлюз")
    System_Ext(oidc_provider, "OIDC Provider", "Сервіс автентифікації")

    Container_Boundary(desnytsia_boundary, "Система «Десниця»") {
        Container(spa, "Admin Web SPA", "React, TypeScript, WebRTC API", "Вебінтерфейс оператора для перегляду екрана та надсилання жестів.")
        Container(mobile_app, "Android Client «Десниця»", "Kotlin, Jetpack Compose, WebRTC", "Мобільний агент із модулями MediaProjection, Accessibility API та SMS-перехоплювачем.")
        Container(gateway, "API Gateway / Reverse Proxy", "Nginx / Go", "Єдина точка входу, TLS-термінація, Rate Limiting та перевірка JWT.")
        Container(signaling, "Signaling Server", "Kotlin, Ktor, Netty", "Оркестрація WebRTC-сесій, обмін SDP та ICE-кандидатами.")
        Container(sms_service, "SMS Trigger Service", "Node.js, TypeScript", "Шифрування (AES-256-GCM) та відправка аварійних SMS-команд.")
        ContainerDb(postgres, "Main Database", "PostgreSQL 16", "Зберігання профілів пристроїв, прав доступу та аудиту сесій.")
        ContainerDb(redis, "Session State Cache", "Redis 7 (In-Memory)", "Зберігання активних WebSocket-з'єднань, TTL сесій та Rate Limit лічильників.")
    }

    Rel(admin, spa, "Працює у браузері", "HTTPS")
    Rel(user, mobile_app, "Взаємодіє з додатком", "Android UI")
    Rel(spa, gateway, "Виконує API-запити", "REST / HTTPS")
    Rel(mobile_app, gateway, "Реєструє пристрій та оновлює статус", "REST / HTTPS")
    Rel(gateway, oidc_provider, "Валідує токени доступу", "HTTPS / OIDC")
    Rel(gateway, signaling, "Маршрутизує керуючі команди", "gRPC / HTTP/2")
    Rel(gateway, sms_service, "Ініціює аварійний виклик", "gRPC / HTTP/2")
    Rel(gateway, postgres, "Читає та записує метадані", "SQL / TCP")
    Rel(spa, signaling, "Обмінюється SDP/ICE", "WebSockets / WSS")
    Rel(mobile_app, signaling, "Обмінюється SDP/ICE", "WebSockets / WSS")
    Rel(signaling, redis, "Зберігає стан активних сесій", "RESP / TCP")
    Rel(sms_service, sms_gateway, "Відправляє SMS-тригер", "HTTPS / REST")
    Rel(sms_gateway, mobile_app, "Доставляє службове SMS", "GSM / SMS")
    Rel(mobile_app, spa, "Транслює відеопотік та приймає жести", "WebRTC / SRTP / UDP")
```

### Наскрізне трасування контейнерів до вимог (Traceability Matrix)
* Контейнер **API Gateway** ([C4 Container](#diagram-level2)) реалізує функціональну вимогу автентифікації [SRS-FUN-05](./srs.md#srs-fun-05) та забезпечує шифрування каналу зв'язку за стандартом TLS 1.3 відповідно до [SRS-NFR-SEC-01](./srs.md#srs-nfr-sec-01).
* Контейнер **Signaling Server** ([C4 Container](#diagram-level2)) виконує оркестрацію WebRTC-сесій згідно з [SRS-FUN-01](./srs.md#srs-fun-01), дотримується ліміту затримки [SRS-NFR-PERF-01](./srs.md#srs-nfr-perf-01) та базується на архітектурному рішенні [ADR-001](./adr/0001-choice-of-technology.md) щодо використання стека Kotlin + Ktor.
* Контейнер **Android Client «Десниця»** ([C4 Container](#diagram-level2)) реалізує захоплення екрана [SRS-FUN-02](./srs.md#srs-fun-02), виконання жестів [SRS-FUN-03](./srs.md#srs-fun-03) та передавання медіапотоку з латентністю < 150 мс згідно з [SRS-NFR-PERF-02](./srs.md#srs-nfr-perf-02).
* Контейнер **SMS Trigger Service** ([C4 Container](#diagram-level2)) забезпечує роботу аварійного каналу відновлення зв'язку [SRS-FUN-04](./srs.md#srs-fun-04) та підвищує загальну доступність системи до рівня [SRS-NFR-REL-01](./srs.md#srs-nfr-rel-01).

---

## 2.2. Компонентне моделювання критичного сервісу системи

### <a id="diagram-level3"></a>C4 Level 3: Component Diagram (Signaling Server)

```mermaid
C4Component
    title Діаграма компонентів (C4 Level 3) — Signaling Server (Ktor)

    Container_Ext(clients, "Admin SPA / Android Client", "WebSockets / WSS", "Зовнішні клієнти сигналізації.")
    Container_Ext(gateway, "API Gateway", "gRPC / HTTP/2", "Внутрішній шлюз керуючих команд.")
    ContainerDb_Ext(redis, "Redis Session Cache", "RESP / TCP", "In-Memory сховище станів.")

    Boundary(signaling_boundary, "Signaling Server (Kotlin / Ktor)") {
        Component(ws_controller, "WebSocket Inbound Controller", "Ktor WebSockets Plugin", "Приймає вхідні WSS-з'єднання та десеріалізує JSON-фрейми.")
        Component(grpc_controller, "gRPC Internal Endpoint", "gRPC Kotlin Stub", "Приймає команди ініціації сесій від API Gateway.")
        Component(auth_guard, "JWT Auth & RBAC Guard", "Ktor Interceptor", "Перевіряє підпис JWT-токена та права доступу до пристрою.")
        Component(dto_validator, "Payload Schema Validator", "Kotlinx Serialization", "Валідує структуру SDP та ICE-повідомлень.")
        Component(session_service, "Session Orchestration Service", "Kotlin Domain Service", "Реалізує бізнес-логіку створення кімнат, маршрутизації SDP та таймаутів.")
        Component(session_repo, "ISessionRepository (Port)", "Kotlin Interface", "Абстракція доступу до сховища станів (Dependency Inversion).")
        Component(redis_adapter, "Redis Session Adapter", "Lettuce Async Client", "Асинхронна реалізація репозиторію для роботи з Redis.")
        Component(error_handler, "Global Exception & Telemetry Handler", "Ktor StatusPages / Micrometer", "Перехоплює винятки, формує коди помилок та експортує метрики в Prometheus.")
    }

    Rel(clients, ws_controller, "Встановлює дуплексний канал", "WebSockets / WSS")
    Rel(gateway, grpc_controller, "Передає команду ініціації", "gRPC / HTTP/2")
    Rel(ws_controller, auth_guard, "Передає контекст з'єднання", "Pipeline Call")
    Rel(grpc_controller, auth_guard, "Перевіряє службовий токен", "Interceptor Call")
    Rel(auth_guard, dto_validator, "Передає авторизований запит", "Pipeline Call")
    Rel(dto_validator, session_service, "Викликає доменну логіку", "DI / Method Call")
    Rel(session_service, session_repo, "Оперує станом сесії", "Interface Call")
    Rel(redis_adapter, session_repo, "Реалізує інтерфейс", "Implements")
    Rel(redis_adapter, redis, "Виконує команди HSET/GET/EXPIRE", "RESP / TCP")
    Rel(ws_controller, error_handler, "Делегує непередбачені винятки", "Exception Propagation")
```

### Опис компонентів та трасування
* **JWT Auth & RBAC Guard** ([C4 Component](#diagram-level3)) гарантує перевірку прав доступу перед створенням сесії відповідно до [SRS-FUN-05](./srs.md#srs-fun-05).
* **Session Orchestration Service** ([C4 Component](#diagram-level3)) ізолює доменну логіку маршрутизації SDP-пакетів через інверсію залежностей (`ISessionRepository`) згідно з [ADR-001](./adr/0001-choice-of-technology.md).
* **Global Exception & Telemetry Handler** ([C4 Component](#diagram-level3)) забезпечує експорт метрик продуктивності для виконання [SRS-FUN-06](./srs.md#srs-fun-06) та контролю лімітів [SRS-NFR-PERF-01](./srs.md#srs-nfr-perf-01).
