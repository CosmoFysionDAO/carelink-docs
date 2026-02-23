# Техническое Задание (ТЗ): Структура Базы Данных (PostgreSQL)

**Версия:** 1.0
**Документ:** Архитектура БД (Database Schema)
**Статус:** Согласовано

---

## 1. Введение
Данный документ описывает структуру реляционной базы PostgreSQL, необходимую для управления идентификацией (users), профилями (user_profiles), семьями (families), ролевым доступом (family_members), инвайтами и сессиями в проекте CareLink.

## 2. Схемы Таблиц

### 2.1. Таблица `users` (Учетные записи)
Ядро идентификации пользователя. Хранит только данные для входа и флаги статуса.
*   `id` (UUID) - Primary Key
*   `email` (VARCHAR, Unique, Nullable) - Для Web2 пользователей.
*   `wallet_address` (VARCHAR, Unique, Nullable) - Для Web3 пользователей (ECDSA адреса).
*   `nft_token_id` (VARCHAR, Unique, Nullable) - ID NFT-аватара для доступа к премиум-функциям.
*   `onboarding_passed` (BOOLEAN, Default: `false`) - Флаг прохождения всех шагов онбординга.
*   `created_at`, `updated_at` (TIMESTAMP)

### 2.2. Таблица `user_profiles` (Персональные данные)
Обеспечивает изоляцию публичных данных профиля от приватных данных учетной записи.
*   `user_id` (UUID) - Primary Key, Foreign Key -> `users.id` (ON DELETE CASCADE)
*   `first_name` (VARCHAR)
*   `last_name` (VARCHAR)
*   `date_of_birth` (DATE) - Критично для расчета возраста и COPPA.
*   `avatar_url` (VARCHAR)
*   `created_at`, `updated_at` (TIMESTAMP)

### 2.3. Таблица `families` (Семьи / Дома)
*   `id` (UUID) - Primary Key
*   `name` (VARCHAR) - Отображаемое имя (например, "Семья Смитов").
*   `family_type` (ENUM) - `['solo', 'partnership', 'co_parenting']`. Контролирует логику транзишенов и доступа.
*   `settings` (JSONB) - Конфигурация интерфейса и уведомлений.
*   `created_at` (TIMESTAMP)

### 2.4. Таблица `family_members` (Связи RBAC)
Ядро системы Role-Based Access Control (RBAC).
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
*   `token_hash` (VARCHAR, Unique) - Хеш токена приглашения (SHA-256). Сам токен в БД не хранится!
*   `target_email` (VARCHAR, Nullable) - Для адресных инвайтов по Email.
*   `role` (ENUM) - Роль, которая будет выдана при принятии.
*   `circle` (ENUM) - Круг доверия.
*   `status` (ENUM) - `['pending', 'accepted', 'expired', 'revoked']`.
*   `expires_at` (TIMESTAMP) - TTL инвайта (обычно 48 часов).

### 2.6. Таблица `refresh_tokens` (Управление сессиями)
Необходима для реализации "Отзыва устройств" и Refresh Token Rotation.
*   `id` (UUID) - Primary Key
*   `user_id` (UUID) - Foreign Key -> `users.id`
*   `token_hash` (VARCHAR, Unique) - Хеш refresh-токена.
*   `device_info` (VARCHAR)
*   `ip_address` (INET)
*   `is_revoked` (BOOLEAN, Default: `false`)
*   `expires_at` (TIMESTAMP)
*   `created_at` (TIMESTAMP)

## 3. Требования к Индексам (Performance & Security)
*   `CREATE UNIQUE INDEX idx_users_wallet ON users(wallet_address) WHERE wallet_address IS NOT NULL;`
*   `CREATE INDEX idx_fam_members_user ON family_members(user_id);`
*   `CREATE UNIQUE INDEX idx_invites_token ON invites(token_hash);`
*   `CREATE INDEX idx_refresh_tokens_user ON refresh_tokens(user_id) WHERE is_revoked = false;`

---
## Задачи для реализации (Implementation Tasks)
1. **[Task] Создать базовые миграции:** Написать `up.sql` и `down.sql` для таблиц `users`, `user_profiles`, `families`, `family_members`. Обязательно использовать ENUM-типы для `role`, `circle`, `family_type`.
2. **[Task] Создать миграции для сессий и инвайтов:** Написать миграции для таблиц `invites` и `refresh_tokens`, гарантируя правильные каскадные удаления (`ON DELETE CASCADE`).
3. **[Task] Добавить индексы:** Убедиться, что уникальные индексы для Partial Indexes (например, `idx_users_wallet`) добавлены в миграциях.
4. **[Task] Написать Repository-слой на Go:** Реализовать методы в `users.go`, `families.go`, `invites.go` для выполнения CRUD-операций через `database/sql` или `pgx`.
