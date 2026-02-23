# Техническое Задание (ТЗ): Сервис Авторизации (Auth Middleware)

**Версия:** 1.0
**Документ:** Архитектура Сервиса Авторизации (Auth Service Mechanics)
**Статус:** Согласовано

---

## 1. Введение
Данный документ описывает процессы генерации токенов (JWT), валидации запросов и защиты эндпоинтов (Resource & Scope Guarding) в CareLink API.

## 2. Механика JWT (Access Token)
При успешном логине (проверка подписи кошелька, OAuth) ядро приложения генерирует JWT Access Token (RFC 7519) сроком жизни ~15 минут.

### Структура `CareLinkClaims` (Payload):
```json
{
  "iss": "carelink.network",
  "sub": "uuid-пользователя",
  "exp": 1710000000,
  "jti": "unique-session-uuid", // Уникальный ID сессии для защиты от подмены и кражи
  "fgp": "hash-fingerprint", // Привязка к конкретному клиенту (Device Binding)
  "uid": "uuid-пользователя",
  "fid": "uuid-активной-семьи", 
  "role": "parent",
  "scope": "onboarding" // Опционально. "full_access" если пользователь прошел онбординг.
}
```
**Легенда защиты JWT:**
1.  **`jti` (JWT ID):** Сервер связывает `jti` с таблицей `refresh_tokens`. Если пользователь нажимает "Выйти со всех устройств", сервер инвалидирует этот `jti` в Redis/DB. `Auth Middleware` проверяет, не отозван ли `jti` доверяемого токена, что превращает *stateless* JWT в *semi-stateful* (обеспечивая мгновенный kill switch при краже токена).
2.  **`fgp` (Fingerprint Binding):** Чтобы украденный JWT нельзя было использовать на другом ПК, при логине генерируется `fingerprint` (например, на основе хеша `User-Agent + Client-IP` или специального ключа в Secure HttpOnly Cookie). Если злоумышленник скопирует токен из Headers и попытается отправить с другого IP/браузера, `AuthGuard` заметит несовпадение `fgp` из токена с текущим отпечатком клиента и заблокирует запрос.

**Логика `scope`:** Если `onboarding_passed == false` (в таблице `users`), Auth Service принудительно выдает токен со `scope: "onboarding"`.

## 3. Механика Web3/NFT Авторизации (Proof of Possession & On-Chain Query)
Так как клиентской стороне нельзя доверять (кто угодно может прислать `{"wallet": "0x123", "nft": "456"}`), сервер обязан самостоятельно проверять факт владения кошельком и NFT. Это реализуется в 2 этапа:

### Этап 1: Доказательство владения ключом (SIWE - Sign-In with Ethereum)
Чтобы убедиться, что пользователь действительно владеет кошельком (а не просто подсмотрел чужой адрес в блокчейне):
1. **Nonce:** Клиент делает запрос к `GET /api/v1/auth/nonce`. Сервер генерирует случайную строку (`nonce`), сохраняет ее в Redis (с TTL 5 минут) и возвращает клиенту.
2. **Signature:** Клиент кошельком (или Embedded Wallet) криптографически подписывает сообщение, содержащее этот `nonce`.
3. **Verify:** Клиент отправляет на сервер `POST /api/v1/auth/verify_wallet` передавая `wallet_address` и `signature`. Сервер, используя пакет вроде `go-ethereum/crypto`, восстанавливает публичный ключ из подписи и проверяет, совпадает ли он с `wallet_address` и действителен ли `nonce`.

### Этап 2: On-Chain проверка наличия NFT
Только после того, как сервер убедился, что клиент = владелец кошелька, сервер проверяет наличие NFT:
1. **RPC Request:** Сервер делает RPC-запрос в блокчейн-сеть (через провайдера типа Alchemy, Infura или собственный узел).
2. **Smart Contract Call:** Сервер читает состояние смарт-контракта CareLink (стандарт ERC-721/1155), вызывая метод `ownerOf(tokenId)` или `balanceOf(wallet, tokenId)`.
3. **Commit:** Если блокчейн подтверждает, что кошелек действительно владеет этим токеном, сервер записывает `wallet_address` и `nft_token_id` в таблицу `users` и генерирует JWT Access Token.

## 4. Цепочка Middleware (API Gateway)

Архитектура API защищается через трехслойный паттерн Middleware на Golang.

### 3.1. Layer 1: AuthGuard Middleware
*   **Задача**: Криптографическая валидация токена.
*   **Алгоритм**:
    1. Парсит заголовок `Authorization: Bearer <token>`.
    2. Проверяет цифровую подпись (алгоритм RS256 или публичные ключи JWKS).
    3. Проверяет срок действия (`exp`).
    4. Инжектит структуру `CareLinkClaims` в `context.Context` (`r.Context()`), передавая запрос дальше.

### 3.2. Layer 2: ScopeGuard Middleware
*   **Задача**: Защита от обхода онбординга.
*   **Алгоритм**:
    1. Извлекает `CareLinkClaims` из контекста.
    2. Если `scope == "onboarding"`, токен имеет право вызывать **только** беплый список онбординг-эндпоинтов:
        - `PATCH /api/v1/users/me`
        - `POST /api/v1/me/onboarding/complete`
    3. Любые обращения к Семейному Реестру или бюджетам отклоняются с кодом `403 Forbidden` (или `401 Unauthorized`).

### 3.3. Layer 3: RBAC Resource Guard Middleware
*   **Задача**: Data Isolation и ролевой контроль.
*   **Алгоритм**:
    1. Проверка Семьи: Запрашиваемый ID семьи (в URL, например `/api/v1/families/{id}/ledger`) должен строго совпадать с полем `fid` в JWT. Если нет — `403 Forbidden`.
    2. Проверка Роли: Сверяет поле `role` из JWT с требованиями эндпоинта. Например, попытка роли `child` обратиться к `POST /api/v1/invites` будет немедленно сброшена.

## 4. Взаимодействие с Refresh Tokens
Для продления сессий используется Endpoint `POST /api/v1/auth/refresh`.
Сервер делает следующее:
1. Хеширует полученный от клиента token (через алгоритм SHA-256).
2. Ищет в БД (`refresh_tokens`): `WHERE token_hash = ? AND is_revoked = false AND expires_at > NOW()`.
3. Осуществляет **Refresh Token Rotation**: генерирует новую пару (Access + Refresh), а старый refresh-токен помечает флагом `is_revoked = true`. Это защищает от кражи session cookies (Replay Attacks).

---
## Задачи для реализации (Implementation Tasks)
1. **[Task] Реализовать структуры Claims:** Создать Go-структуру `CareLinkClaims`, наследующую `jwt.RegisteredClaims`, с добавлением полей `uid`, `fid`, `role`, `scope`.
2. **[Task] Написать `AuthMiddleware`:** Извлечь логику валидации заголовка `Authorization` и проброса `CareLinkClaims` в `context.Context`.
3. **[Task] Написать `ScopeGuardMiddleware`:** Реализовать логику блокировки (403 Forbidden) не-онбординговых эндпоинтов для пользователей со статусом `scope: "onboarding"`.
4. **[Task] Написать `RBACGuardMiddleware`:** Реализовать валидацию `fid` в URL по отношению к `fid` в токене, а также валидацию роли для защиты ресурсов `invites` и `ledger`.
5. **[Task] Логика Refresh Rotation:** Закодировать `POST /api/v1/auth/refresh` хэндлер, реализующий хеширование SHA-256, инвалидацию старого токена в БД и выдачу новой пары токенов.
