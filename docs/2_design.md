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

---

## 2.4. Проєктування та моделювання баз даних

Шар збереження даних реалізовано на базі реляційної СКБД **PostgreSQL 16** (3NF) та In-Memory сховища **Redis 7** для станів WebRTC-сесій (відповідно до вимог [SRS-FUN-06](./srs.md#srs-fun-06) та [SRS-NFR-PERF-01](./srs.md#srs-nfr-perf-01)).

```mermaid
erDiagram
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

## 2.5. Специфікація міжсервісних контрактів (API)

Деталізовану специфікацію ендпоінтів взаємодії клієнтів та **API Gateway** у форматі **OpenAPI 3.0.3** (автентифікація JWT Bearer, валідація полів та обробка статусів `400/401/404/429/502`) зафіксовано у файлі [openapi.yaml](./api/openapi.yaml). Контракт реалізує функціональні вимоги [SRS-FUN-01](./srs.md#srs-fun-01), [SRS-FUN-04](./srs.md#srs-fun-04) та [SRS-FUN-05](./srs.md#srs-fun-05).

---

## 2.6. Моделювання логіки критичних вузлів

### Алгоритм 1. Дешифрування та виконання аварійного SMS-тригера (Android Client)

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

### Алгоритм 2. Оркестрація WebRTC-сесії та маршрутизація ICE-кандидатів (Signaling Server)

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

### Алгоритм 3. Валідація та виконання керуючих жестів (Android Accessibility API)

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

## 2.7. Інтеграційний аудит та верифікація цілісності доменів

### Production Readiness Report
1. **API-to-Database Alignment:** Усі атрибути специфікації [openapi.yaml](./api/openapi.yaml) (`device_id`, `phone_number`, `status`, `connection_mode`, `delivery_status`, `expires_at`) повністю відповідають типам даних та обмеженням таблиць PostgreSQL 16 (`DEVICES`, `REMOTE_SESSIONS`, `SMS_TRIGGERS`).
2. **Logic-to-API/Data Alignment:** Стан сесій (`PENDING`, `ACTIVE`, `RECONNECTING`, `CLOSED`, `FAILED`) та режими передачі (`P2P_DIRECT`, `TURN_RELAY`), що обробляються у критичних алгоритмах, уніфіковані з контрактом API та схемою БД.
3. **Висновок:** Конфлікти інтеграції відсутні. Архітектурна документація Розділу 2 готова до переходу на етап реалізації коду (базується на [ADR-001](./adr/0001-choice-of-technology.md)).
