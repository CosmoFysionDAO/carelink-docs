# CareLink App — Спецификация Экранов & Cursor AI Промпт

  

> **Стек:** React Native + Expo SDK 51+ | TypeScript | Expo Router v3 | NativeWind / Tamagui | Zustand | React Query v5

  

---

  

## ЧАСТЬ 1 — ОПИСАНИЕ ЭКРАНОВ (Screen Specifications)

  

---

  

### ЭКРАН 1: Splash Screen & Fingerprint Collection

  

**Файл:** `app/index.tsx` (entry point)

  

**Что отображается:**

- Полноэкранный фон с градиентом бренда (тёмно-синий → фиолетовый)

- Логотип CareLink по центру с анимацией появления (`FadeIn` через `react-native-reanimated`)

- Subtle loading indicator (пульсирующий круг под лого)

- Текст: "Инициализация защищённой сессии…" (мелкий, снизу)

  

**Что происходит (невидимо для юзера):**

```typescript

// В useEffect при монтировании:

1. expo-device → DeviceType, modelName, osVersion, brand

2. expo-application → applicationId, nativeBuildVersion

3. expo-crypto → UUID (или читаем из SecureStore если уже есть)

4. Собираем объект FingerprintPayload и сохраняем в Zustand + SecureStore

5. Проверяем наличие Access Token в SecureStore:

- Есть валидный → router.replace('/(main)/dashboard')

- Есть Refresh → пробуем тихий рефреш → redirect

- Нет → router.replace('/(auth)/welcome')

```

  

**Длительность:** минимум 1.5с (UX), максимум 4с (timeout на fingerprint)

  

---

  

### ЭКРАН 2: Welcome / Выбор типа входа

  

**Файл:** `app/(auth)/welcome.tsx`

  

**Что отображается:**

```

┌─────────────────────────────────┐

│ [Иллюстрация семьи / lottie] │

│ │

│ Добро пожаловать в CareLink │

│ Ваш защищённый семейный │

│ реестр │

│ │

│ ┌─────────────────────────┐ │

│ │ Войти через Email/Google│ │ ← стандартная кнопка (outline)

│ └─────────────────────────┘ │

│ │

│ ┌─────────────────────────┐ │

│ │ 🔐 Подключить Кошелёк │ │ ← primary кнопка (solid)

│ └─────────────────────────┘ │

│ ✦ Рекомендуется для полной │ ← badge/chip над Web3 кнопкой

│ приватности │ цвет: emerald, иконка щита

│ │

│ [Политика · Условия] │

└─────────────────────────────────┘

```

  

**Компоненты:**

- `BadgeRecommended` — анимированный пульсирующий бейдж над Web3-кнопкой (`Animated.loop`)

- `SocialAuthButton` — кнопка Google через `expo-auth-session`

- `Web3ConnectButton` — запускает WalletConnect flow

  

**Навигация:**

- Email/Google → `/(auth)/email-signin`

- Кошелёк → `/(auth)/web3-connect`

  

---

  

### ЭКРАН 3: Sign-In with Ethereum (Web3 Flow)

  

**Файл:** `app/(auth)/web3-connect.tsx`

  

**Что отображается:**

```

┌─────────────────────────────────┐

│ ← Назад │

│ │

│ [Иконка кошелька / анимация] │

│ │

│ Подключите ваш Web3 кошелёк │

│ │

│ ┌─────────────────────────┐ │

│ │ 🦊 MetaMask │ │

│ └─────────────────────────┘ │

│ ┌─────────────────────────┐ │

│ │ 🛡 Trust Wallet │ │

│ └─────────────────────────┘ │

│ ┌─────────────────────────┐ │

│ │ ··· Другие кошельки │ │

│ └─────────────────────────┘ │

│ │

│ [STATE: "Ожидание подписи..."] │ ← появляется после выбора

│ [Spinner + текст сообщения] │

└─────────────────────────────────┘

```

  

**Состояния (StateMachine):**

| State | UI |

|---|---|

| `idle` | Список кошельков |

| `connecting` | Spinner "Подключаемся..." |

| `awaiting_signature` | "Подпишите сообщение в кошельке" + nonce preview |

| `verifying` | "Проверяем подпись на сервере..." |

| `success` | Checkmark + авторедирект |

| `error` | Текст ошибки + кнопка "Попробовать снова" |

  

**Логика:**

```typescript

1. GET /auth/nonce → { nonce: "12345" }

2. Формируем: "Log in to CareLink. Nonce: 12345"

3. WalletConnect signPersonalMessage(message, address)

4. POST /auth/web3/verify → { access_token, refresh_token, scope }

5. Сохраняем оба токена в SecureStore (Keychain/EncryptedSharedPreferences)

6. Сохраняем scope в Zustand authStore

7. router.replace('/(onboarding)/chat') если scope === 'onboarding'

router.replace('/(main)/dashboard') если scope === 'full_access'

```

  

---

  

### ЭКРАН 4: AI-Чат Онбординг (Медиатор)

  

**Файл:** `app/(onboarding)/chat.tsx`

  

**Что отображается:**

```

┌─────────────────────────────────┐

│ Медиатор CareLink [●] live │ ← header, аватар бота

├─────────────────────────────────┤

│ │

│ ╭──────────────────────╮ │

│ │ Привет! Я ваш личный │ 🤖 │ ← bubble бота (левый)

│ │ медиатор. Как вас зовут│ │

│ ╰──────────────────────╯ │

│ │

│ ╭──────────────────╮ │

│ 👤 │ Александр │ │ ← bubble юзера (правый)

│ ╰──────────────────╯ │

│ │

│ ╭──────────────────────╮ │

│ │ Александр, что вам │ 🤖 │

│ │ нужно, чтобы чувство- │ │

│ │ вать себя услышанным? │ │

│ ╰──────────────────────╯ │

│ [typing indicator ···] │

│ │

├─────────────────────────────────┤

│ [Поле ввода... ] [➤ Отправить]│

└─────────────────────────────────┘

```

  

**Ключевые детали UI:**

- `FlatList` инвертированный (`inverted`) для чата снизу вверх

- Typing indicator — 3 пульсирующих точки пока бот "думает"

- Каждый ответ юзера → `PATCH /api/v1/users/me` с `{ onboarding_answers: [...] }` (debounced)

- Локальный кэш ответов в Zustand + AsyncStorage (черновик)

- `KeyboardAvoidingView` с корректным `behavior` для iOS/Android

- Прогресс-бар сверху (шаг 1/3 онбординга)

- Плавная анимация появления каждого нового bubble (`SlideInLeft/SlideInRight`)

  

---

  

### ЭКРАН 5: Личный Кодекс (Personal Code Review)

  

**Файл:** `app/(onboarding)/personal-code.tsx`

  

**Что отображается:**

```

┌─────────────────────────────────┐

│ Ваш Личный Кодекс [2/3] │

│ │

│ Мы выявили ваши ключевые │

│ Потребности и Ценности: │

│ │

│ ┌── Потребности ──────────┐ │

│ │ [← свайп влево удалить]│ │

│ │ ✦ Быть услышанным │ │ ← карточка (свайп)

│ │ [✕ удалить] │ │

│ └─────────────────────────┘ │

│ │

│ ┌── Ценности ─────────────┐ │

│ │ ✦ Честность │ │

│ │ ✦ Стабильность │ │

│ └─────────────────────────┘ │

│ │

│ [Редактировать карточку] │

│ │

│ [Продолжить →] │

└─────────────────────────────────┘

```

  

**Компоненты:**

- `SwipeableCard` — через `react-native-gesture-handler` + `Reanimated`

- Свайп влево → удалить (красный фон с иконкой корзины)

- Свайп вправо → подтвердить (зелёный фон с галочкой)

- `EditableTag` — тап на карточку → inline редактирование текста

- Данные приходят из `GET /api/v1/users/me` (поле `needs_values`)

  

---

  

### ЭКРАН 6: Принятие Ответственности (Final Onboarding Step)

  

**Файл:** `app/(onboarding)/commitment.tsx`

  

**Что отображается:**

```

┌─────────────────────────────────┐

│ [3/3] │

│ │

│ ⚖ Кодекс Ответственного │

│ Родителя │

│ │

│ ┌─────────────────────────┐ │

│ │ [ScrollView манифеста] │ │ ← скролл обязателен перед

│ │ 1. Я обязуюсь... │ │ активацией кнопки

│ │ 2. Я буду... │ │

│ │ ... │ │

│ │ [конец документа ✓] │ │

│ └─────────────────────────┘ │

│ │

│ ☐ Я прочитал и принимаю │ ← checkbox (обязателен)

│ ответственность │

│ │

│ ┌─────────────────────────┐ │

│ │ ✓ Я принимаю │ │ ← кнопка ЗАБЛОКИРОВАНА пока

│ │ ответственность │ │ не проскроллил + не чекнул

│ └─────────────────────────┘ │

└─────────────────────────────────┘

```

  

**Логика активации кнопки:**

```typescript

const canProceed = hasScrolledToBottom && hasCheckedBox;

// POST /api/v1/me/onboarding/complete

// → получаем новый JWT с scope: "full_access"

// → обновляем SecureStore + Zustand

// → router.replace('/(main)/dashboard')

```

  

---

  

### ЭКРАН 7: Family Dashboard (Главная)

  

**Файл:** `app/(main)/dashboard.tsx`

  

**Что отображается:**

```

┌─────────────────────────────────┐

│ Доброе утро, Александр 🔔 ⚙ │

│ [Solo / Partnership / Co-Par.] │ ← badge статуса семьи

├─────────────────────────────────┤

│ │

│ ┌── 📅 Ближайшие события ──┐ │

│ │ Завтра: Школа, 8:30 │ │ ← виджет (горизонт. скролл)

│ │ Пт: Врач, 15:00 │ │

│ └───────────────────────────┘ │

│ │

│ ┌── 📜 Последние решения ───┐ │

│ │ 22 фев: Поездка к бабушке│ │ ← последние 3 из Ledger

│ │ ✓ Подписано обоими │ │

│ └───────────────────────────┘ │

│ │

│ ┌── 💰 Финансы ─────────────┐ │

│ │ Общий бюджет: 45 000 ₽ │ │

│ │ [Прогресс-бар расходов] │ │

│ └───────────────────────────┘ │

│ │

├─────────────────────────────────┤

│ 🏠 📜 ➕ 👨‍👩‍👧 🔐 │ ← Bottom Tab Bar

└─────────────────────────────────┘

```

  

**Данные:** React Query с `staleTime: 30s`, pull-to-refresh, skeleton loaders

  

---

  

### ЭКРАН 8: Family Ledger (Семейный Реестр)

  

**Файл:** `app/(main)/ledger.tsx`

  

**Что отображается:**

```

┌─────────────────────────────────┐

│ Семейный Реестр [+ Доб] │

├─────────────────────────────────┤

│ Фильтр: [Все] [Договор] [Реш.] │

│ │

│ ── 22 февраля 2025 ── │

│ ┌─────────────────────────┐ │

│ │ 🔐 Поездка к бабушке │ │ ← иконка 🔐 = Web3 подпись

│ │ Алекс → Подписано │ │

│ │ Мария → Подписано │ │

│ │ [Просмотреть детали] │ │

│ └─────────────────────────┘ │

│ │

│ ── 18 февраля 2025 ── │

│ ┌─────────────────────────┐ │

│ │ 📋 Режим сна │ │

│ │ Алекс → Подписано │ │

│ └─────────────────────────┘ │

└─────────────────────────────────┘

```

  

**Bottom Sheet "Добавить правило":**

```

┌─────────────────────────────────┐

│ Новое правило / договорённость │

│ │

│ [Название правила...] │

│ [Описание...] │

│ Категория: [Выбрать ▼] │

│ │

│ ⚠ Требуется крипто-подпись │ ← только для co_parenting

│ (статус: Co-Parenting) │

│ │

│ [Отменить] [Подписать и доб.] │

└─────────────────────────────────┘

```

  

**Web3 Signing Flow (co_parenting):**

```typescript

// Перед POST /api/v1/ledger/rules:

const payload = { rule: formData, timestamp: Date.now() }

const payloadHash = ethers.utils.keccak256(JSON.stringify(payload))

const signature = await walletProvider.signMessage(payloadHash)

// Отправляем: { ...payload, signature }

// Защита от Replay: сервер проверяет timestamp (не старше 5 мин)

```

  

---

  

### ЭКРАН 9: Family Settings & Инвайты

  

**Файл:** `app/(main)/family-settings.tsx`

  

**Что отображается:**

```

┌─────────────────────────────────┐

│ Настройки Семьи │

├─────────────────────────────────┤

│ Члены семьи │

│ ┌─────────────────────────┐ │

│ │ 👤 Александр [Родитель]│ │

│ │ 👤 Мария [Родитель]│ │

│ │ 👦 Никита [Ребёнок] │ │

│ └─────────────────────────┘ │

│ │

│ ┌─────────────────────────┐ │ ← СКРЫТО если role === 'child'

│ │ 📨 Пригласить участника│ │ (RBAC: проверяем из JWT claim)

│ └─────────────────────────┘ │

│ │

│ Тип семьи: [Co-Parenting ▼] │

│ │

│ Статус: Активна ✓ │

└─────────────────────────────────┘

```

  

**Генерация инвайта:**

```typescript

// Получаем токен от сервера

const { invite_token } = await api.post('/api/v1/family/invite')

// Формируем Deep Link

const deepLink = `carelink://invite?token=${invite_token}`

// Share через expo-sharing

await Share.share({ message: deepLink, title: 'Приглашение в CareLink' })

```

  

**Universal Links конфиг (`app.json`):**

```json

{

"intentFilters": [{

"action": "VIEW",

"data": [{ "scheme": "carelink" }],

"category": ["DEFAULT", "BROWSABLE"]

}]

}

```

  

---

  

### ЭКРАН 10: Управление Сессиями (Security & Privacy)

  

**Файл:** `app/(main)/security.tsx`

  

**Что отображается:**

```

┌─────────────────────────────────┐

│ Безопасность и Приватность │

├─────────────────────────────────┤

│ Активные сессии │

│ │

│ ┌─────────────────────────┐ │

│ │ 📱 iPhone 14 Pro │ │

│ │ Сейчас · Москва │ │

│ │ [Текущая сессия] ← badge │ │

│ └─────────────────────────┘ │

│ │

│ ┌─────────────────────────┐ │

│ │ 💻 MacBook Chrome │ │

│ │ 2 часа назад · Москва │ │

│ └─────────────────────────┘ │

│ │

│ ┌─────────────────────────────┐│

│ │ ⚠ Завершить все другие ││ ← деструктивная кнопка (красная)

│ │ сессии ││

│ └─────────────────────────────┘│

│ │

│ [Выйти из аккаунта] │

└─────────────────────────────────┘

```

  

**Логика "Завершить все сессии":**

```typescript

// Confirmation Alert перед действием

Alert.alert('Подтверждение', 'Завершить все другие сессии?', [

{ text: 'Отмена', style: 'cancel' },

{ text: 'Завершить', style: 'destructive', onPress: async () => {

await api.delete('/api/v1/auth/sessions/all-except-current')

// Текущий jti остаётся валидным

showToast('Все сессии завершены')

}}

])

```

  

---

  

## ЧАСТЬ 2 — CURSOR AI ПРОМПТ

[[CURSOR AI ПРОМПТ]]

---

  

## HOW YOU RESPOND

  

When writing code:

1. Always use TypeScript with strict types — no implicit `any`

2. Validate API responses with Zod before using them

3. Handle ALL error states explicitly (network error, 401, 403, 500, offline)

4. Comment security-critical sections with `// SECURITY:` prefix

5. Comment Web3 complexity with `// WEB3:` prefix explaining what's happening in plain language

6. Use `// UX:` comments for non-obvious UX decisions

7. Always consider both iOS and Android behavior differences

8. Write accessible components (accessibilityLabel, accessibilityRole, accessibilityHint)

  

When reviewing or debugging:

- First check: is the token stored securely? (AsyncStorage = IMMEDIATE red flag)

- Check refresh interceptor for race conditions (multiple simultaneous refreshes)

- Verify ScopeGuard is applied at the layout level, not just component level

- For Web3 issues: always check if nonce was fetched fresh, signature matches expected format

  

When asked about architecture decisions:

- Explain the security implications

- Provide the "why" behind the pattern, not just the "how"

- Consider the mobile-specific attack vectors (rooted devices, man-in-the-middle, deep link hijacking)

  

You write production-ready code. No TODOs left behind. No console.logs in production paths. Every async operation has error handling. Every user-facing action has loading state.

```

  

---

  

## БЫСТРЫЙ СТАРТ: Команды для инициализации проекта

  

```bash

# Создать проект

npx create-expo-app@latest carelink --template expo-template-blank-typescript

  

# Навигация

npx expo install expo-router react-native-safe-area-context react-native-screens

  

# Безопасное хранилище

npx expo install expo-secure-store

  

# Анимации

npx expo install react-native-reanimated react-native-gesture-handler

  

# Состояние и запросы

npm install zustand @tanstack/react-query axios

  

# Web3

npm install ethers @walletconnect/universal-provider @walletconnect/modal-react-native

  

# UI

npm install nativewind tailwindcss @gorhom/bottom-sheet

  

# Утилиты

npx expo install expo-device expo-application expo-crypto expo-sharing

npm install zod

```

  

---

  

*Документ сгенерирован на основе TechSpec-Mobile-App.md v1.0*

*CareLink App — React Native Expo Specification*