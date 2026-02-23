# Техническое Задание (ТЗ): Сервис Авторизации и Структура Базы Данных (Auth & DB Schema)

**Версия:** 1.0
**Модули:** Authentication Service, Database Schema
**Аудитория:** Backend Developers, DBA, Security Engineers

---

## 1. Введение
Данный документ описывает низкоуровневую архитектуру Сервиса Авторизации (Auth Service) и структуру реляционной базы данных (PostgreSQL), необходимую для обеспечения гибридного онбординга (Web2/Web3) и ролевой модели доступа (RBAC) в проекте CareLink.

## 2. Структура Базы Данных (PostgreSQL Schema)

База данных должна обеспечивать строгую ссылочную целостность и поддержку сложных структур семьи.

### 2.1. Таблица `users` (Учетные записи)
Ядро идентификации пользователя. Хранит только данные для входа и флаги статуса.
*   `id` (UUID) - Primary Key
*   `email` (VARCHAR, Unique, Nullable) - Для Web2 пользователей или инвайтов по почте.
*   `wallet_address` (VARCHAR, Unique, Nullable) - Для Web3 пользователей (ECDSA адреса).
*   `nft_token_id` (VARCHAR, Unique, Nullable) - ID NFT-аватара для доступа к премиум-функциям.
*   `onboarding_passed` (BOOLEAN, Default: `false`) - Флаг прохождения всех шагов онбординга (вкл. Личный Кодекс).
*   `created_at`, `updated_at` (TIMESTAMP)

### 2.2. Таблица `user_profiles` (Персональные данные)
Разделение с `users` необходимо для безопасности: профиль можно запрашивать для публичного отображения, учетную запись — нет.
*   `user_id` (UUID) - Primary Key, Foreign Key -> `users.id` (ON DELETE CASCADE)
*   `first_name` (VARCHAR)
*   `last_name` (VARCHAR)
*   `date_of_birth` (DATE) - Критично для расчета возраста и COPPA (защита данных детей).
*   `avatar_url` (VARCHAR)
*   `created_at`, `updated_at` (TIMESTAMP)

### 2.3. Таблица `families` (Семьи / Дома)
*   `id` (UUID) - Primary Key
*   `name` (VARCHAR) - Отображаемое имя (например, "Семья Смитов").
*   `family_type` (ENUM) - `['solo', 'partnership', 'co_parenting']`. Критично для UI и логики видимости данных.
*   `settings` (JSONB) - Конфигурация (например, часовой пояс по умолчанию).
*   `created_at` (TIMESTAMP)

### 2.4. Таблица `family_members` (Связи RBAC)
Таблица, связывающая пользователя с семьей и определяющая его права (Role-Based Access Control).
*   `family_id` (UUID) - Foreign Key -> `families.id` (ON DELETE CASCADE)
*   `user_id` (UUID) - Foreign Key -> `users.id` (ON DELETE CASCADE)
*   `role` (ENUM) - `['founder', 'parent', 'co_parent', 'child', 'relative', 'tutor']`.
*   `circle` (ENUM) - `['inner', 'outer']`. (Внутренний круг видит чувствительные данные, внешний — только расписание).
*   `status` (ENUM) - `['active', 'invited', 'suspended']`.
*   `joined_at` (TIMESTAMP)
*   *Primary Key:* `(family_id, user_id)`

### 2.5. Таблица `invites` (Приглашения)
*   `id` (UUID) - Primary Key
*   `family_id` (UUID) - Foreign Key -> `families.id`
*   `inviter_id` (UUID) - Foreign Key -> `users.id` (кто создал)
*   `token_hash` (VARCHAR, Unique) - Хеш токена приглашения (SHA-256). Сам токен в БД не хранится в открытом виде!
*   `target_email` (VARCHAR, Nullable) - Если инвайт отправлен на конкретную почту.
*   `role` (ENUM) - Роль, которая будет выдана при принятии.
*   `circle` (ENUM) - Круг доверия.
*   `status` (ENUM) - `['pending', 'accepted', 'expired', 'revoked']`.
*   `expires_at` (TIMESTAMP) - TTL инвайта (обычно 48 часов).

### 2.6. Таблица `refresh_tokens` (Управление сессиями)
Необходима для реализации требований "Отзыв сессий (Device Revocation)" из Security Backlog.
*   `id` (UUID) - Primary Key
*   `user_id` (UUID) - Foreign Key -> `users.id`
*   `token_hash` (VARCHAR, Unique) - Хеш refresh-токена.
*   `device_info` (VARCHAR) - User-Agent или имя устройства.
*   `ip_address` (INET)
*   `is_revoked` (BOOLEAN, Default: `false`)
*   `expires_at` (TIMESTAMP)
*   `created_at` (TIMESTAMP)

---

## 3. Сервис Авторизации (Auth Service Mechanics)

### 3.1. Генерация JWT (Access Token)
При успешном логине (проверка подписи кошелька или пароля/OAuth), Auth Service генерирует JWT (стандарт RFC 7519) сроком жизни ~15 минут.

**Структура `CareLinkClaims` (Payload):**
```json
{
  "iss": "carelink.network",
  "sub": "uuid-пользователя",
  "exp": 1710000000,
  "uid": "uuid-пользователя",
  "fid": "uuid-активной-семьи", 
  "role": "parent",
  "scope": "onboarding" // Опционально. Либо "full_access"
}
```
*Важно:* Если `onboarding_passed == false` в таблице `users`, поле `scope` принудительно устанавливается в `"onboarding"`.

### 3.2. Middleware (JWT & Scope Guard)
Архитектура API защищается через цепочку Middleware на Golang.

1.  **AuthMiddleware:**
    *   Парсит заголовок `Authorization: Bearer <token>`.
    *   Проверяет криптографическую подпись JWT (RS256 или JWKS, если ключи ротируются).
    *   Проверяет срок действия (`exp`).
    *   Помещает `CareLinkClaims` в `context.Context` HTTP-запроса.
2.  **ScopeGuardMiddleware:**
    *   Проверяет поле `scope` из токена.
    *   Если `scope == "onboarding"`, любые попытки обратиться к эндпоинтам кроме белого списка (`PATCH /api/v1/users/me`, `POST /api/v1/me/onboarding/complete`) будут отклонены с кодом `403 Forbidden` (или `401`).
3.  **RBACMiddleware (Resource Guard):**
    *   Проверяет наличие доступа к запрашиваемому ресурсу. Запрашиваемый `family_id` в URL должен совпадать с `fid` в токене (Data Isolation).
    *   Проверяет `role`. (Например, попытка создать инвайт `POST /api/v1/invites` пользователем с ролью `child` возвращает `403 Forbidden`).

### 3.3. Взаимодействие с Refresh Tokens
Когда Access Token (JWT) истекает, клиент отправляет Refresh Token на эндпоинт `POST /api/v1/auth/refresh`.
Сервер делает следующее:
1. Хеширует полученный токен (SHA-256).
2. Ищет в БД (`refresh_tokens`): `WHERE token_hash = ? AND is_revoked = false AND expires_at > NOW()`.
3. Если найдено, генерирует новую пару Access и Refresh токенов, а старый помечает `is_revoked = true` (предотвращение Replay атак с Refresh-токенами, так называемое *Refresh Token Rotation*).

## 4. Требования к Индексам (Performance & Security)
Для предотвращения DDoS атак на базу данных и ускорения выборок необходимо добавить следующие индексы:
*   `CREATE UNIQUE INDEX idx_users_wallet ON users(wallet_address) WHERE wallet_address IS NOT NULL;`
*   `CREATE INDEX idx_fam_members_user ON family_members(user_id);`
*   `CREATE UNIQUE INDEX idx_invites_token ON invites(token_hash);`
*   `CREATE INDEX idx_refresh_tokens_user ON refresh_tokens(user_id) WHERE is_revoked = false;`
