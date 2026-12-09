# РОЗДІЛ 2. ОБҐРУНТУВАННЯ АРХІТЕКТУРНИХ РІШЕНЬ ТА ПРОЄКТУВАННЯ СИСТЕМИ

## 2.1. Обґрунтування архітектурного стилю та патернів проєктування

Для розподіленої платформи віддаленого адміністрування та технічної підтримки мобільних пристроїв «Десниця» обрано **гібридний подієво-керований мікросервісний архітектурний стиль із прямим Peer-to-Peer (P2P) каналом передавання медіаданих** (`Event-Driven Microservices + WebRTC P2P`), поєднаний із принципами **Clean Architecture (Hexagonal / Ports & Adapters)** на рівні внутрішньої організації окремих сервісів.

Таке архітектурне рішення технічно забезпечує виконання критичних нефункціональних вимог, зафіксованих у [srs.md](./srs.md) та обґрунтованих у [ADR-001](./adr/0001-choice-of-technology.md):

* **Мінімізація затримки медіапотоку ([SRS-NFR-PERF-02](./srs.md#srs-nfr-perf-02)):** Відеотрансляція екрана (`MediaProjection API`) та потік керуючих жестів (`Accessibility API`) передаються безпосередньо між мобільним агентом (`Android Client`) та вебінтерфейсом оператора (`Admin Web SPA`) за протоколами `WebRTC / SRTP / UDP` (`End-to-End Latency < 150 мс`). Виключення централізованого сервера ретрансляції зі шляху проходження медіапакетів у режимі `P2P_DIRECT` усуває проміжну буферизацію на бекенді. Резервний сервер ретрансляції (`TURN Relay`) залучається виключно при блокуванні прямого з'єднання симетричним NAT.
* **Висока пропускна здатність сигнального контуру ([SRS-NFR-PERF-01](./srs.md#srs-nfr-perf-01)):** Управління станами сесій, обмін дескрипторами `SDP` та кандидатами `ICE` винесено в асинхронний сервіс `Signaling Server` (`Kotlin / Ktor / Netty`), який використовує неблокуючі корутини та зберігає ефемерний стан кімнат в In-Memory сховищі `Redis 7` (`TTL = 300 с`), гарантуючи `p95 Latency < 200 мс` при навантаженні `500 RPS`.
* **Відмовостійкість та доступність ([SRS-NFR-REL-01](./srs.md#srs-nfr-rel-01)):** Декомпозиція серверного контуру на ізольовані сервіси (`API Gateway`, `Signaling Server`, `SMS Trigger Service`) забезпечує `SLA >= 99.9%`. У разі деградації мобільного інтернету система перемикається на незалежний позасмуговий канал відновлення через зашифровані SMS-команди (`AES-256-GCM`).

На мікрорівні всередині критичних сервісів застосовано такі інженерні патерни:

1. **Ports & Adapters та Repository Pattern:** Усередині `Signaling Server` бізнес-логіка (`Session Core Service`) взаємодіє зі сховищем станів через інтерфейс-порт `ISessionRepository`, реалізований в адаптері `RedisSessionAdapter` (`Lettuce`) через **Dependency Injection (DI)**, що усуває жорстку зв'язність коду (`Tight Coupling`).
2. **Chain of Responsibility (Конвеєр перехоплювачів Pipeline):** Обробка запитів у `Ktor` організована послідовно: `JWT & RBAC Guard` $\rightarrow$ `Schema Validator` $\rightarrow$ `Session Core Service` із перехопленням винятків у `Error & Telemetry`.
3. **Circuit Breaker та Exponential Backoff Retry:** Взаємодія із зовнішнім `SMS Gateway` захищена патерном `Circuit Breaker`, а повторне підключення `Android Client` до `Signaling Server` після SMS-тригера реалізовано через `Exponential Backoff` (`2^attempt * 1000 мс`, `MaxRetries := 3`).
4. **Optimistic Locking:** Лічильник `version` у таблиці `REMOTE_SESSIONS` запобігає стану гонитви (`Race Condition`) при одночасному оновленні статусу з WebSocket-каналу та модуля SMS-відновлення.

---

## 2.2. Контекстне та контейнерне моделювання системи

### <a id="diagram-level1"></a>C4 Level 1: System Context Diagram

```mermaid
C4Context
    title Діаграма системного контексту (C4 Level 1) — Система «Десниця»
    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")

    Person(admin, "Адміністратор", "Оператор підтримки,<br/>який керує пристроєм")
    Person(user, "Кінцевий користувач", "Власник Android-пристрою<br/>з низькою цифровою грамотністю")

    System(desnytsia, "Система «Десниця»", "Платформа віддаленого<br/>адміністрування Android<br/>(WebRTC + SMS-тригери)")
    System_Ext(oidc_provider, "OAuth 2.0 / OIDC Provider", "Зовнішній провайдер<br/>автентифікації та JWT")

    System_Ext(sms_gateway, "SMS Gateway", "Телекомунікаційний шлюз<br/>аварійних SMS-тригерів")

    Rel(admin, desnytsia, "Керує сесією та<br/>переглядає екран", "HTTPS / WSS / WebRTC")
    Rel(user, desnytsia, "Надає системні<br/>дозволи", "Android UI")
    Rel(desnytsia, oidc_provider, "Валідує токени<br/>операторів", "HTTPS / OIDC")
    Rel(desnytsia, sms_gateway, "Надсилає аварійні<br/>SMS-команди", "SMPP / HTTPS")
```

### <a id="diagram-level2"></a>C4 Level 2: Container Diagram

```mermaid
C4Container
    title Контейнерна діаграма (C4 Level 2) — Система «Десниця»
    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")

    Person(admin, "Адміністратор", "Оператор підтримки")
    Person(user, "Кінцевий користувач", "Власник Android-пристрою")

    Container_Boundary(desnytsia_boundary, "Система «Десниця»") {
        Container(spa, "Admin Web SPA", "React, TypeScript", "Вебінтерфейс оператора<br/>(екран та жести)")
        Container(mobile_app, "Android Client", "Kotlin, Jetpack Compose", "Мобільний агент<br/>(MediaProjection, Accessibility)")

        Container(gateway, "API Gateway", "Nginx / Go", "TLS-термінація, Rate Limit<br/>та перевірка JWT")
        Container(signaling, "Signaling Server", "Kotlin, Ktor, Netty", "Оркестрація WebRTC<br/>та обмін SDP / ICE")

        Container(sms_service, "SMS Trigger Service", "Node.js, TypeScript", "Шифрування AES-256-GCM<br/>та черга SMS-тригерів")
        ContainerDb(postgres, "Main Database", "PostgreSQL 16", "Профілі пристроїв,<br/>сесії та аудит-логи")

        ContainerDb(redis, "Session State Cache", "Redis 7 (In-Memory)", "Активні WSS-з'єднання<br/>та TTL сесій")
    }

    System_Ext(oidc_provider, "OIDC Provider", "Сервіс автентифікації")
    System_Ext(sms_gateway, "SMS Gateway", "Телеком-шлюз")

    Rel(admin, spa, "Працює у браузері", "HTTPS")
    Rel(user, mobile_app, "Взаємодіє з агентом", "Android UI")
    Rel(mobile_app, spa, "Відеопотік та жести", "WebRTC / SRTP")

    Rel(spa, gateway, "API-запити", "REST / HTTPS")
    Rel(mobile_app, gateway, "Реєстрація пристрою", "REST / HTTPS")
    Rel(spa, signaling, "Сигналінг SDP/ICE", "WebSockets / WSS")
    Rel(mobile_app, signaling, "Сигналінг SDP/ICE", "WebSockets / WSS")

    Rel(gateway, signaling, "Керуючі команди", "gRPC / HTTP/2")
    Rel(gateway, sms_service, "Запуск SMS-тригера", "gRPC / HTTP/2")
    Rel(gateway, postgres, "Читання / запис", "SQL / TCP")
    Rel(signaling, redis, "Стан сесій", "RESP / TCP")

    Rel(gateway, oidc_provider, "Перевірка JWT", "HTTPS / OIDC")
    Rel(sms_service, sms_gateway, "Відправка SMS", "HTTPS / REST")
```

### Наскрізне трасування контейнерів до вимог (Traceability Matrix)

* Контейнер **API Gateway** ([C4 Container](#diagram-level2)) реалізує вимогу автентифікації [SRS-FUN-05](./srs.md#srs-fun-05) та шифрування каналу за стандартом TLS 1.3 згідно з [SRS-NFR-SEC-01](./srs.md#srs-nfr-sec-01).
* Контейнер **Signaling Server** ([C4 Container](#diagram-level2)) виконує оркестрацію WebRTC-сесій згідно з [SRS-FUN-01](./srs.md#srs-fun-01) та лімітом затримки [SRS-NFR-PERF-01](./srs.md#srs-nfr-perf-01).
* Контейнер **Android Client** ([C4 Container](#diagram-level2)) реалізує захоплення екрана [SRS-FUN-02](./srs.md#srs-fun-02) та виконання жестів [SRS-FUN-03](./srs.md#srs-fun-03) із затримкою < 150 мс згідно з [SRS-NFR-PERF-02](./srs.md#srs-nfr-perf-02).
* Контейнер **SMS Trigger Service** ([C4 Container](#diagram-level2)) забезпечує роботу аварійного каналу відновлення [SRS-FUN-04](./srs.md#srs-fun-04) та доступність рівня [SRS-NFR-REL-01](./srs.md#srs-nfr-rel-01).

---

## 2.3. Компонентне моделювання та опис серверного ядра

### <a id="diagram-level3"></a>C4 Level 3: Component Diagram (Signaling Server)

```mermaid
C4Component
    title Діаграма компонентів (C4 Level 3) — Signaling Server (Ktor)
    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")

    Container_Ext(clients, "Admin SPA / Android", "WebSockets / WSS", "Зовнішні клієнти")
    Container_Ext(gateway, "API Gateway", "gRPC / HTTP/2", "Внутрішній шлюз")

    Boundary(signaling_boundary, "Signaling Server (Kotlin / Ktor)") {
        Component(ws_controller, "WebSocket Controller", "Ktor WebSockets", "Приймає WSS-фрейми")
        Component(grpc_controller, "gRPC Endpoint", "gRPC Kotlin Stub", "Команди від Gateway")

        Component(auth_guard, "JWT & RBAC Guard", "Ktor Interceptor", "Перевіряє токен та права")
        Component(error_handler, "Error & Telemetry", "StatusPages / Micrometer", "Обробка помилок та метрики")

        Component(dto_validator, "Schema Validator", "Kotlinx Serialization", "Валідація SDP та ICE")
        Component(session_service, "Session Core Service", "Kotlin Domain Service", "Логіка кімнат та таймаутів")

        Component(session_repo, "ISessionRepository", "Kotlin Interface", "Порт сховища (DIP)")
        Component(redis_adapter, "Redis Adapter", "Lettuce Async Client", "Реалізація для Redis")
    }

    ContainerDb_Ext(redis, "Redis Session Cache", "RESP / TCP", "In-Memory сховище")

    Rel(clients, ws_controller, "Дуплексний канал", "WSS")
    Rel(gateway, grpc_controller, "Ініціація сесії", "gRPC")

    Rel(ws_controller, auth_guard, "Контекст сесії", "Pipeline")
    Rel(grpc_controller, auth_guard, "Службовий токен", "Interceptor")
    Rel(ws_controller, error_handler, "Винятки", "Exception")

    Rel(auth_guard, dto_validator, "Авторизований запит", "Pipeline")
    Rel(dto_validator, session_service, "Валідований DTO", "DI Call")
    Rel(session_service, session_repo, "Операції стану", "Interface")

    Rel(redis_adapter, session_repo, "Реалізує порт", "Implements")
    Rel(redis_adapter, redis, "HSET / GET / EXPIRE", "RESP / TCP")
```

### Потік обробки даних у серверному ядрі

1. **Вхідний транспортний рівень (`Inbound Layer`):** `WebSocket Controller` та `gRPC Endpoint` виконують виключно приймання мережевих пакетів та десеріалізацію транспортних фреймів без доступу до бізнес-логіки.
2. **Конвеєр безпеки та валідації (`Security & Validation Pipeline`):** Перехоплювач `JWT & RBAC Guard` верифікує підпис токена та роль суб'єкта, після чого `Schema Validator` перевіряє структуру `SDP/ICE` пакетів. Винятки перехоплюються модулем `Error & Telemetry`.
3. **Доменне ядро (`Core Layer`):** `Session Core Service` реалізує оркестрацію кімнат та контроль таймаутів активності (`300 с`), взаємодіючи з інфраструктурою через абстрактний порт `ISessionRepository`.
4. **Вихідний рівень інфраструктури (`Outbound Layer`):** `Redis Adapter` (клієнт `Lettuce`) реалізує інтерфейс `ISessionRepository`, виконуючи неблокуючі операції `HSET`, `GET` та `EXPIRE` у сховищі `Redis 7`.

---

## 2.4. Контур безпеки програмного рішення (Application Security)

Контур захисту серверного ядра та клієнтських застосунків спроєктовано відповідно до методології **OWASP Top 10** та **OWASP API Security Top 10**:

* **Автентифікація та криптографія токенів (`OWASP API2`):** Використовується протокол `OAuth 2.0 / OIDC` із підписом JWT алгоритмом **RS256 (RSA-2048)** та часом життя `Access Token TTL = 15 хв`. `Refresh Tokens` з ротацією зберігаються у cookie з прапорцями `HttpOnly; Secure; SameSite=Strict` (`Admin Web SPA`) та в апаратному модулі **Android Keystore** (`Android Client`). Локальні сервісні PIN-коди хешуються алгоритмом **Argon2id** (`memory = 65536 KiB`, `iterations = 3`, `parallelism = 4`).
* **Захист від BOLA/IDOR та Mass Assignment (`OWASP API1 / API3`):** У `JWT & RBAC Guard` та SQL-запитах перевіряється предикат власності `DEVICES.owner_user_id = token.sub`. Десеріалізація JSON виконується у суворі `DTO` з параметром `ignoreUnknownKeys = false`, що блокує `Mass Assignment`, а доступ до `PostgreSQL 16` реалізовано через параметризовані `Prepared Statements` (захист від `SQL Injection`).
* **Криптографічний захист каналів та SMS-тригерів:** Зовнішній трафік захищено протоколом **TLS 1.3** (`TLS_AES_256_GCM_SHA384`), медіапотік — протоколом **SRTP**, а SMS-команди шифруються алгоритмом **AES-256-GCM** із 96-бітним `nonce_iv` та часовою міткою `expires_at` (`TTL <= 180 с`) для захисту від `Replay Attacks`.
* **Rate Limiting, Audit Logging та DevSecOps:** На `API Gateway` діє обмежувач `Token Bucket` (`500 RPS` глобально, `5 SMS-тригерів/год` на пристрій). Усі події безпеки фіксуються у таблиці `SESSION_AUDIT_LOGS`, а репозиторій контролюється сканером секретів `gitleaks` та аналізатором образів `Trivy`.

---

## 2.5. Специфікація міжсервісних контрактів та топологія API-маршрутів

Деталізовану специфікацію інтерфейсних контрактів у форматі **OpenAPI 3.0.3** зафіксовано у файлі [openapi.yaml](./api/openapi.yaml). Контракт реалізує функціональні вимоги [SRS-FUN-01](./srs.md#srs-fun-01), [SRS-FUN-04](./srs.md#srs-fun-04) та [SRS-FUN-05](./srs.md#srs-fun-05).

### Карта інтерфейсних маршрутів системи

| ID маршруту | HTTP-метод / gRPC RPC | Топологічний шлях (URI) | Вхідні параметри / Payload | Призначення та Контейнер-обробник |
| :--- | :--- | :--- | :--- | :--- |
| `API-REQ-01` | `POST` | `/api/v1/devices` | Header: `Authorization: Bearer <JWT>`; Body (`JSON`, max `64 KB`): `device_name`, `phone_number` (`E.164`), `fcm_token`, `accessibility_enabled`, `projection_granted` | Реєстрація або оновлення параметрів мобільного пристрою. Обробник: **API Gateway** $\rightarrow$ `HTTP 201 / 400 / 401 / 429`. |
| `API-REQ-02` | `GET` | `/api/v1/devices` | Header: `Authorization: Bearer <JWT>`; Query: `page` (`int >= 1`), `limit` (`int 1..50`) | Пагінована вибірка пристроїв поточного оператора (`owner_user_id = jwt.sub`). Обробник: **API Gateway** $\rightarrow$ `HTTP 200 / 401 / 429`. |
| `API-REQ-03` | `POST` | `/api/v1/sessions` | Header: `Authorization: Bearer <JWT>`; Body (`JSON`, max `64 KB`): `device_id` (`uuid`), `preferred_mode` (`P2P_DIRECT` або `TURN_RELAY`) | Ініціалізація сесії віддаленого керування та реєстрація кімнати. Обробник: **API Gateway** + **Signaling Server** $\rightarrow$ `HTTP 201 / 401 / 404 / 409 / 429`. |
| `API-REQ-04` | `POST` | `/api/v1/devices/{device_id}/sms-triggers` | Header: `Authorization: Bearer <JWT>`; Path: `device_id` (`uuid`); Body (`JSON`, max `64 KB`): `command_type`, `ttl_seconds` (`30..600`) | Шифрування (`AES-256-GCM`) та постановка SMS-тригера в чергу відправки. Обробник: **API Gateway** $\rightarrow$ `gRPC` $\rightarrow$ **SMS Trigger Service** $\rightarrow$ `HTTP 202 / 401 / 404 / 429 / 502`. |
| `API-REQ-05` | `GET` | `/api/v1/sessions/{session_id}/logs` | Header: `Authorization: Bearer <JWT>`; Path: `session_id` (`uuid`); Query: `page` (`int >= 1`), `limit` (`int 1..50`) | Пагінована вибірка аудит-логів сесії з перевіркою прав власності (`BOLA/IDOR Guard`). Обробник: **API Gateway** $\rightarrow$ `HTTP 200 / 401 / 403 / 404`. |

### Наскрізні потоки даних (Data Flows) та мережеві обмеження

* **Потік даних `DF-01` (Встановлення WebRTC-сесії):** `Admin Web SPA` виконує `HTTPS POST /api/v1/sessions` із перевіркою **CORS** (дозволено виключно `https://admin.desnytsia.internal`, `Access-Control-Max-Age: 86400`) та обмеженням **`Max Body Size = 64 KB`**. Після валідації `JWT (RS256)` і перевірки власності `device_id` у `PostgreSQL 16` сервіс створює ключ `session:{session_id}` у `Redis 7`, а клієнти встановлюють `WSS`-канал із `Signaling Server` (ліміт фрейму `SDP` становить **`16 KB`**) для обміну `ICE`-кандидатами та запуску потоку `SRTP`.
* **Потік даних `DF-02` (Аварійний SMS-тригер):** Запит `POST /api/v1/devices/{device_id}/sms-triggers` після перевірки ліміту частоти (`5 SMS/год` на пристрій у `Redis 7`) транслюється по внутрішньому каналу `gRPC / HTTP/2` до `SMS Trigger Service`, де формується шифротекст `AES-256-GCM` із `nonce_iv` та надсилається до зовнішнього `SMS Gateway` під контролем `Circuit Breaker`.

---

## 2.6. Моделювання користувацького досвіду та транзакційних сценаріїв (Use Cases)

Поведінковий контур системи формалізовано за допомогою UML Use Case Diagram (розробленої в середовищі StarUML) та деталізованих специфікацій транзакційних сценаріїв `UC-01` (ініціалізація сесії віддаленого керування) та `UC-03` (аварійне відновлення зв'язку через зашифрований SMS-тригер), що охоплюють `Preconditions`, `Happy Path`, `Postconditions`, альтернативні потоки (`AF-01A`, `AF-01B`, `AF-03A`) та сценарії руйнівних виключень із відкатом транзакцій (`EF-01A`, `EF-01B`, `EF-03A`).

### Моделювання алгоритмів критичних вузлів

#### Алгоритм 1. Дешифрування та виконання аварійного SMS-тригера (Android Client)

```mermaid
graph TD
    Start(["Початок: Отримання вхідного SMS"]) --> ReadInput[/"Ввід: SMS_List, MaxRetries := 3, SecretKey"/]
    ReadInput --> InitIdx["j := 0, TriggerFound := FALSE"]
    InitIdx --> LoopCheck{"j < Length(SMS_List) AND NOT TriggerFound"}
    LoopCheck -- "Ні" --> EndDiscard(["Кінець: Ігнорування звичайного SMS"])
    LoopCheck -- "Так" --> PrefixCheck{"StartsWith(SMS_List[j].body, 'DSNC:')"}
    PrefixCheck -- "Ні" --> IncJ["j := j + 1"]
    IncJ --> LoopCheck
    PrefixCheck -- "Так" --> Decrypt["Payload := DecryptAES256GCM(SMS_List[j], SecretKey)"]
    Decrypt --> AuthCheck{"Payload != NULL AND CurrentTime <= Payload.expires_at"}
    AuthCheck -- "Ні" --> LogSec["AuditEvent := 'INVALID_OR_EXPIRED_TRIGGER'"]
    LogSec --> EndErr(["Кінець: Відхилення тригера"])
    AuthCheck -- "Так" --> TriggerSet["TriggerFound := TRUE, attempt := 1, Connected := FALSE"]
    TriggerSet --> ReconnectLoop{"attempt <= MaxRetries AND NOT Connected"}
    ReconnectLoop -- "Так" --> InitWs["Status := ConnectWebSocket(Payload.session_id)"]
    InitWs --> ConnOk{"Status = 'ACTIVE'"}
    ConnOk -- "Так" --> SetOk["Connected := TRUE, Session.status := 'ACTIVE'"]
    SetOk --> EndSuccess(["Кінець: Канал керування відновлено"])
    ConnOk -- "Ні" --> WaitBackoff["Wait(2 ^ attempt * 1000 ms), attempt := attempt + 1"]
    WaitBackoff --> ReconnectLoop
    ReconnectLoop -- "Ні" --> SetFail["Session.status := 'FAILED'"]
    SetFail --> EndErr
```

#### Алгоритм 2. Оркестрація WebRTC-сесії та маршрутизація ICE-кандидатів (Signaling Server)

```mermaid
graph TD
    Start(["Початок: Запит узгодження WebRTC"]) --> InputData[/"Ввід: session_id, SDP_Offer, Candidates[], TimeoutMs := 5000"/]
    InputData --> FetchRedis["Session := RedisGet('session:' + session_id)"]
    FetchRedis --> ValidSession{"Session != NULL AND (Session.status = 'PENDING' OR Session.status = 'RECONNECTING')"}
    ValidSession -- "Ні" --> ErrResp[/"Вивід: ErrorCode := 'SESSION_UNAVAILABLE'"/]
    ErrResp --> EndStop(["Кінець"])
    ValidSession -- "Так" --> InitIce["i := 0, ValidCount := 0"]
    InitIce --> IceLoop{"i < Length(Candidates)"}
    IceLoop -- "Так" --> CheckCand{"Candidates[i].ip != NULL AND Candidates[i].port > 0"}
    CheckCand -- "Так" --> AppendCand["RedisPushICE(session_id, Candidates[i]), ValidCount := ValidCount + 1"]
    CheckCand -- "Ні" --> SkipCand["Skip(Candidates[i])"]
    AppendCand --> NextI["i := i + 1"]
    SkipCand --> NextI
    NextI --> IceLoop
    IceLoop -- "Ні" --> CheckP2P{"ValidCount > 0 AND ElapsedTime <= TimeoutMs"}
    CheckP2P -- "Так" --> SetP2P["Session.connection_mode := 'P2P_DIRECT', Session.status := 'ACTIVE'"]
    CheckP2P -- "Ні" --> SetTurn["Session.connection_mode := 'TURN_RELAY', Session.status := 'ACTIVE'"]
    SetP2P --> SaveState["RedisSave(Session), DbSyncAsync(Session)"]
    SetTurn --> SaveState
    SaveState --> OutOk[/"Вивід: Session.status, Session.connection_mode"/]
    OutOk --> EndStop
```

#### Алгоритм 3. Валідація та виконання керуючих жестів (Android Accessibility API)

```mermaid
graph TD
    Start(["Початок: Отримання пакета жесту"]) --> InGesture[/"Ввід: Points[], ScreenW, ScreenH, IsServiceBound"/]
    InGesture --> CheckPre{"IsServiceBound = TRUE AND Length(Points) > 0"}
    CheckPre -- "Ні" --> OutErr[/"Вивід: AckStatus := 'ACCESSIBILITY_DENIED'"/]
    OutErr --> EndNode(["Кінець"])
    CheckPre -- "Так" --> InitK["k := 0, IsBoundsValid := TRUE"]
    InitK --> BoundsLoop{"k < Length(Points) AND IsBoundsValid"}
    BoundsLoop -- "Так" --> CheckCoord{"Points[k].x >= 0 AND Points[k].x <= ScreenW AND Points[k].y >= 0 AND Points[k].y <= ScreenH"}
    CheckCoord -- "Так" --> IncK["k := k + 1"]
    IncK --> BoundsLoop
    CheckCoord -- "Ні" --> InvalidBounds["IsBoundsValid := FALSE"]
    InvalidBounds --> BoundsLoop
    BoundsLoop -- "Ні" --> FinalCheck{"IsBoundsValid = TRUE"}
    FinalCheck -- "Ні" --> OutBoundsErr[/"Вивід: AckStatus := 'OUT_OF_BOUNDS'"/]
    OutBoundsErr --> EndNode
    FinalCheck -- "Так" --> BuildPath["GesturePath := BuildStroke(Points)"]
    BuildPath --> Dispatch["ExecResult := DispatchGesture(GesturePath)"]
    Dispatch --> OutAck[/"Вивід: AckStatus := ExecResult"/]
    OutAck --> EndNode
```

---

## 2.7. Проєктування та документування моделей даних

Шар збереження даних реалізовано на базі реляційної СКБД **PostgreSQL 16** (зведеної до Третьої нормальної форми — 3NF) та In-Memory сховища **Redis 7** для станів WebRTC-сесій (відповідно до вимог [SRS-FUN-06](./srs.md#srs-fun-06) та [SRS-NFR-PERF-01](./srs.md#srs-nfr-perf-01)).

```mermaid
erDiagram
    direction TB
    USERS ||--o{ DEVICES : "адмініструє (1:M)"
    USERS ||--o{ REMOTE_SESSIONS : "ініціює (1:M)"
    DEVICES ||--o{ REMOTE_SESSIONS : "приймає (1:M)"
    DEVICES ||--o{ SMS_TRIGGERS : "отримує (1:M)"
    REMOTE_SESSIONS ||--o{ SESSION_AUDIT_LOGS : "фіксує події (1:M)"

    USERS {
        uuid user_id PK
        varchar_120 email UK
        varchar_32 role
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    DEVICES {
        uuid device_id PK
        uuid owner_user_id FK
        varchar_64 device_name
        varchar_20 phone_number UK
        varchar_64 fcm_token
        boolean accessibility_enabled
        boolean projection_granted
        timestamptz last_seen_at
        timestamptz created_at
        timestamptz deleted_at
    }

    REMOTE_SESSIONS {
        uuid session_id PK
        uuid operator_id FK
        uuid device_id FK
        varchar_24 status
        varchar_16 connection_mode
        int avg_latency_ms
        int version
        timestamptz started_at
        timestamptz ended_at
    }

    SMS_TRIGGERS {
        uuid trigger_id PK
        uuid device_id FK
        varchar_32 command_type
        text encrypted_payload
        varchar_64 nonce_iv
        varchar_24 delivery_status
        int retry_count
        timestamptz created_at
        timestamptz expires_at
    }

    SESSION_AUDIT_LOGS {
        uuid log_id PK
        uuid session_id FK
        varchar_48 event_code
        inet client_ip
        jsonb metadata
        timestamptz recorded_at
    }
```

### План індексування

* **B-Tree індекси:** `idx_users_email`, `idx_devices_phone_e164` для швидкого пошуку під час вхідних SMS-подій.
* **Partial Index:** `idx_sessions_device_status` для активних сеансів (`PENDING`, `ACTIVE`, `RECONNECTING`).
* **GIN Index:** `idx_audit_metadata_gin` для JSONB-атрибутів журналу аудиту.

---

## 2.8. Інтеграційний аудит та висновок про готовність архітектури до реалізації

### Production Readiness Report

1. **API-to-Database Alignment:** Усі атрибути специфікації [openapi.yaml](./api/openapi.yaml) (`device_id`, `phone_number`, `status`, `connection_mode`, `delivery_status`, `expires_at`) повністю відповідають типам даних та обмеженням таблиць PostgreSQL 16 (`DEVICES`, `REMOTE_SESSIONS`, `SMS_TRIGGERS`).
2. **Logic-to-API/Data Alignment:** Статуси сесій (`PENDING`, `ACTIVE`, `RECONNECTING`, `CLOSED`, `FAILED`) та режими передачі (`P2P_DIRECT`, `TURN_RELAY`), що обробляються у критичних алгоритмах, уніфіковані з контрактом API та схемою БД.
3. **Інженерний висновок:** Конфлікти інтеграції відсутні. Архітектурна документація Розділу 2 готова до переходу на етап програмної реалізації.

---

## Висновки до розділу 2

У результаті виконання етапу архітектурного проєктування сформовано цілісну модель розподіленої платформи віддаленого адміністрування мобільних пристроїв «Десниця», яка поєднує подієво-керований мікросервісний бекенд із прямим низьколатентним медіаканалом `WebRTC / SRTP`. Застосування гексагональної архітектури (`Ports & Adapters`), патернів `Repository`, `Dependency Injection`, `Circuit Breaker` та `Optimistic Locking` забезпечує ізоляцію доменної логіки, відмовостійкість при деградації стільникових мереж та досягнення цільових показників продуктивності (`Latency < 150 мс` для медіапотоку та `< 200 мс` для сигнального контуру).

Використання багаторівневої візуалізації за методологією `C4 Model` (`Levels 1–3`), формалізація прецедентів у `UML Use Case Diagram` та деталізація транзакційних сценаріїв (`Happy Path`, `Alternative Flows`, `Exception Flows`) дозволили виявити та усунути критичні граничні випадки на етапі проєктування. Спроєктований контур безпеки (`Application Security`) із застосуванням `OAuth 2.0 / OIDC (RS256)`, `Argon2id`, `AES-256-GCM`, валідації `DTO` та захисту від `BOLA/IDOR` гарантує відповідність системи вимогам `OWASP Top 10`.

Складено реляційну модель даних `PostgreSQL 16` у третій нормальній формі, налаштовано гібридне кешування в `Redis 7`, описано міжсервісний контракт `OpenAPI 3.0.3` та формалізовано алгоритми критичних вузлів. Проведений інтеграційний аудит підтвердив повну узгодженість між моделями даних, API-маршрутами та серверною логікою, що створює завершене інженерне підґрунтя для програмної реалізації системи у наступному розділі.
