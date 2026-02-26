# CareLink App — Google Stitch Prompts

## stitch.withgoogle.com · Platform: Mobile · Mode: Experimental (Gemini 2.5 Pro)

> **Как использовать:**
> 
> 1. Открыть stitch.withgoogle.com → New Design → **Mobile** → **Experimental Mode**
> 2. Скопировать промпт целиком (от `---START---` до `---END---`)
> 3. Вставить в поле и нажать **Generate designs**
> 4. Для состояний — использовать **follow-up промпты** в чате Stitch
> 
> **Дизайн-токены для всех экранов (вставлять в каждый промпт):** `8pt grid · border-radius: 16px cards, 12px inputs, 100px buttons · font: Inter · colors: primary #5B4FCF (deep violet), accent #00C896 (emerald), bg #0D0B1A (dark navy), surface #1A1730, text-primary #F2F0FF, text-secondary #9B97B8 · shadows: 0 4px 24px rgba(91,79,207,0.18)`

---

## ЭКРАН 1 — Splash Screen

### Промпт: Splash / Default State

```
---START---
Context: CareLink is a secure family registry app for co-parenting coordination, combining Web3 authentication with AI-powered onboarding. Target users: parents aged 28–45 who want privacy-first family management.

Screen: Splash Screen — the very first screen users see when launching the app. Its purpose is to establish brand trust and signal security while the app initializes in the background.

Layout:
- Full-screen dark navy background (#0D0B1A) with a subtle radial gradient bloom of deep violet (#5B4FCF at 20% opacity) centered behind the logo
- Centered vertically: a geometric shield-plus-family icon logo (40pt), below it the wordmark "CareLink" in Inter SemiBold 28pt in color #F2F0FF
- Tagline below logo: "Ваш защищённый семейный реестр" in Inter Regular 14pt, color #9B97B8
- Bottom 20% of screen: a slim horizontal progress bar (4pt height, rounded, color #5B4FCF, animated fill from 0% to 70%), centered
- Below progress bar: small caption "Инициализация защищённой сессии…" in 12pt #9B97B8
- No navigation bar, no status bar elements, truly full-bleed

Design: Dark theme. Premium fintech aesthetic. Minimal elements. The logo should feel like it's slightly glowing (add a soft violet radial glow behind it). Overall mood: trustworthy, private, sophisticated.

Design tokens: 8pt grid, Inter font, border-radius 16px, primary #5B4FCF, bg #0D0B1A, text #F2F0FF, secondary text #9B97B8.
---END---
```

### Follow-up для состояния: Error (не удалось инициализировать)

```
Now show the same Splash Screen but in an ERROR STATE: replace the progress bar and caption with a centered error card (border-radius 16px, background #1A1730, border 1px solid #FF4D6D). Inside the card: a red warning icon (24pt), title "Ошибка подключения" in 16pt semibold #FF4D6D, body "Проверьте интернет-соединение и попробуйте снова" in 14pt #9B97B8, and a full-width button "Повторить" with background #5B4FCF, white text, border-radius 100px, height 52pt. Keep the logo and dark background.
```

---

## ЭКРАН 2 — Welcome / Выбор входа

### Промпт: Welcome / Default State

```
---START---
Context: CareLink is a privacy-first family registry app with both Web2 (email/Google) and Web3 (crypto wallet) authentication. Target users: parents who value data sovereignty, aged 28–45.

Screen: Welcome Screen — the main entry point for unauthenticated users. Goal: clearly present two login paths and nudge users toward the more private Web3 option.

Layout (top to bottom, 8pt grid):
- Top 35% of screen: full-width illustration area — abstract animated-style artwork of two adult silhouettes with a small child between them, rendered in deep violet/teal gradient, on the dark navy background. Warm and trustworthy, not corporate.
- App name "CareLink" centered, Inter Bold 26pt, #F2F0FF
- Subtitle "Защищённое пространство для вашей семьи" centered, Inter Regular 14pt, #9B97B8, max 2 lines
- 24pt gap
- First button (outline style): full-width, height 56pt, border 1.5px solid #5B4FCF, border-radius 100px, label "Войти через Email / Google" in #F2F0FF 16pt SemiBold, left-aligned Google icon inside
- 12pt gap
- Second button (primary filled): full-width, height 56pt, background gradient (135deg, #5B4FCF → #7B6FE8), border-radius 100px, label "🔐 Подключить Кошелёк" in #FFFFFF 16pt SemiBold
- ABOVE the second button (overlapping its top edge): a small badge/chip — pill shape, background #00C896 (emerald), text "✦ Рекомендуется для полной приватности" in 11pt white Bold, with a small shield icon on the left. This badge is positioned centered above the Web3 button.
- Bottom: two text links "Политика конфиденциальности" · "Условия использования" in 12pt #9B97B8, centered, with a dot separator

Design: Dark theme. The Web3 button should visually dominate. The recommendation badge should glow subtly (add a soft emerald drop shadow on the badge). Clean, modern, premium feel.

Design tokens: 8pt grid, Inter font, border-radius 16px/100px buttons, primary #5B4FCF, accent #00C896, bg #0D0B1A, surface #1A1730.
---END---
```

### Follow-up: Loading state (нажали кнопку Google)

```
Show the same Welcome Screen but in a LOADING STATE after tapping "Войти через Email/Google": overlay a semi-transparent scrim (#0D0B1A at 80%) on the whole screen. In the center, show a floating card (bg #1A1730, border-radius 24px, padding 32pt, shadow 0 8px 32px rgba(91,79,207,0.3)): a circular spinner (32pt, stroke #5B4FCF, animated), text below "Открываем Google…" in 15pt #9B97B8. The two buttons are still visible but dimmed at 40% opacity under the scrim.
```

---

## ЭКРАН 3 — Web3 Connect (SIWE Flow)

### Промпт: Wallet Selection / Idle State

```
---START---
Context: CareLink app Web3 authentication. The user chose to connect a crypto wallet. This screen guides them through wallet selection and the Sign-In with Ethereum (SIWE) process. Target: privacy-conscious parents, many may be new to Web3 — UX must feel reassuring, not technical.

Screen: Web3 Connect — Wallet Selection (IDLE state). Goal: let user pick their wallet provider in a familiar, non-intimidating way.

Layout:
- Top navigation bar: back chevron left (icon #9B97B8), centered title "Подключить Кошелёк" Inter SemiBold 17pt #F2F0FF, no right action
- 32pt below nav: centered wallet icon illustration (64pt circle, bg #1A1730, border 1.5px solid #5B4FCF, glow effect) with a lock/chain symbol inside in violet
- Heading below icon: "Выберите ваш кошелёк" Inter Bold 22pt #F2F0FF, centered
- Subheading: "Ваш ключ — ваши данные. Мы никогда не получаем доступ к вашим средствам." Inter Regular 14pt #9B97B8, centered, max-width 280pt
- 24pt gap
- Wallet list (vertical, full-width cards):
  - Card 1: height 64pt, bg #1A1730, border-radius 16px, border 1px solid #2A2540. Left: MetaMask fox icon 36pt. Center: "MetaMask" Inter SemiBold 16pt #F2F0FF, subtitle "Самый популярный" 12pt #9B97B8. Right: chevron right #5B4FCF
  - Card 2: same structure. Icon: Trust Wallet blue shield. Name: "Trust Wallet", subtitle "Мобильный кошелёк"
  - Card 3: same structure. Icon: grid of dots (WalletConnect logo). Name: "WalletConnect", subtitle "Любой совместимый кошелёк"
- 16pt gap after list
- Helper text centered: "🔒 Соединение защищено end-to-end шифрованием" in 12pt #9B97B8

Design: Dark theme, cards should have subtle violet left-border accent (3px) on hover/selected state. Professional and trustworthy. Not "crypto bro" aesthetic — more like a premium banking app.

Design tokens: 8pt grid, Inter, radius 16px, primary #5B4FCF, bg #0D0B1A, surface #1A1730.
---END---
```

### Follow-up: Awaiting Signature State

```
Show the AWAITING SIGNATURE STATE for the same Web3 Connect screen. Keep the dark background and navigation bar. Replace the wallet list with:
- A centered animated wallet illustration (the selected MetaMask fox icon, 64pt, pulsing glow animation)
- Large text: "Подтвердите вход" Inter Bold 22pt #F2F0FF, centered
- Body text: "В вашем кошельке появился запрос на подпись. Это НЕ транзакция — средства не списываются." Inter Regular 14pt #9B97B8, centered, max 300pt wide
- A message preview card (bg #1A1730, border-radius 16px, border 1px dashed #5B4FCF, padding 16pt):
  - Label "Сообщение для подписи:" 11pt #9B97B8 uppercase
  - Content: "Log in to CareLink. Nonce: 7X9KP2" in Inter Mono 13pt #00C896
- Below card: a subtle animated loader — 3 sequential dots appearing (typing indicator style) in #5B4FCF
- At bottom: text link "Отменить" in 14pt #9B97B8, centered
```

### Follow-up: Error State

```
Now show the WEB3 ERROR STATE on the same screen. The user rejected the signature request. Show:
- Same dark background and nav bar
- Centered: a red circle icon (64pt, bg rgba(255,77,109,0.1), border 1.5px solid #FF4D6D) with an X symbol inside in #FF4D6D
- Title: "Подпись отклонена" Inter Bold 22pt #F2F0FF, centered
- Body: "Вы отменили подписание сообщения. Средства в безопасности. Попробуйте снова." 14pt #9B97B8 centered
- Primary button: "Попробовать снова" full-width, bg gradient #5B4FCF→#7B6FE8, height 56pt, radius 100px
- Secondary text link: "Выбрать другой кошелёк" 14pt #9B97B8 centered below button
```

---

## ЭКРАН 4 — AI Onboarding Chat

### Промпт: Chat / Active Conversation State

```
---START---
Context: CareLink family app. After first login, users must complete an AI-guided onboarding where a "Mediator" AI bot asks deep personal questions to build their parenting profile (needs, values). This feels like therapy-lite crossed with a privacy-respecting onboarding. Users: first-time parents going through app setup.

Screen: AI Onboarding Chat — ACTIVE CONVERSATION STATE. A messenger-like interface where the AI mediator (bot) has already asked a first question and the user has responded.

Layout (messenger pattern):
- Navigation bar: no back button (onboarding is required). Center: avatar (32pt circle, violet gradient with "M" monogram) + "Медиатор CareLink" Inter SemiBold 15pt #F2F0FF. Right: a green dot "в сети" 11pt #00C896. Background: dark navy
- PROGRESS BAR just below nav: slim 4pt bar, full width. Left label "Шаг 1 из 3" 11pt #9B97B8. Filled 33% in #5B4FCF, unfilled #2A2540, radius 100px
- CHAT AREA (scrollable, inverted list, newest at bottom):
  - Bot bubble (left aligned): bg #1A1730, border-radius 18px 18px 18px 4px, max-width 75%, padding 12pt 16pt. Text: "Привет! Я ваш личный медиатор. Давайте познакомимся. Как вас зовут?" Inter Regular 15pt #F2F0FF. Below text: timestamp "10:42" 11pt #9B97B8
  - User bubble (right aligned): bg #5B4FCF, border-radius 18px 18px 4px 18px, max-width 70%, padding 12pt 16pt. Text: "Александр" Inter Regular 15pt #FFFFFF
  - Bot bubble (left): same style. Text: "Александр, рад познакомиться! Скажите — что вам нужно, чтобы чувствовать себя услышанным в важных разговорах?" Multi-line, same style.
  - TYPING INDICATOR bubble (left aligned): bg #1A1730, same border-radius, width 60pt, height 36pt. Inside: 3 dots (8pt each, #9B97B8) with a pulsing/bouncing animation implied by showing them at different opacities (0.3, 0.6, 1.0)
- INPUT BAR (pinned to bottom, above keyboard): bg #1A1730, top border 1px solid #2A2540. Inside: text input field bg #0D0B1A, border-radius 100px, height 44pt, placeholder "Напишите ответ…" #9B97B8, left padding 16pt. To the right of input: circular send button (44pt, bg #5B4FCF, paper plane icon white 20pt)

Design: Messenger aesthetic, dark theme. Bot bubbles should feel slightly glowing (very subtle violet ambient shadow). The typing indicator creates warmth and patience. No harsh dividers — soft separation between zones.

Design tokens: 8pt grid, Inter, radius 18px bubbles, primary #5B4FCF, bg #0D0B1A, surface #1A1730.
---END---
```

### Follow-up: Empty/Start State

```
Show the INITIAL STATE of the same AI Chat screen — before any messages have appeared. The chat area shows only one bot bubble with the first greeting: "Привет! Я ваш личный медиатор. Давайте познакомимся. Как вас зовут?" followed immediately by the typing indicator bubble. The input field is empty and has a subtle pulsing placeholder. Keep all other elements the same. Add a very subtle full-height gradient from transparent to #0D0B1A at the very top of the chat area (fade effect for scroll).
```

---

## ЭКРАН 5 — Личный Кодекс (Swipeable Cards)

### Промпт: Personal Code / Review State

```
---START---
Context: CareLink onboarding step 2. The AI analyzed the user's chat answers and generated a set of personal "Needs" and "Values" cards. The user must swipe to confirm or delete each card, and can tap to edit the text. This is a critical moment — users see themselves reflected in the app for the first time.

Screen: Personal Code Review — REVIEW STATE with cards visible.

Layout:
- Navigation bar: no back. Center: "Личный Кодекс" Inter SemiBold 17pt #F2F0FF. Progress indicator: "2/3" in a pill (bg #1A1730, border 1px solid #5B4FCF, violet text)
- Subtitle text: "Мы выявили ваши ключевые ценности. Свайпните карточки — влево чтобы удалить, вправо чтобы подтвердить." Inter Regular 13pt #9B97B8, centered, 2 lines, 24pt top margin
- SECTION HEADER: "✦ Потребности" Inter SemiBold 13pt #9B97B8 uppercase, left-aligned with 4px left accent bar in #5B4FCF
- SWIPEABLE CARD (prominent, full-width minus 32pt margins):
  - bg #1A1730, border-radius 20px, border 1px solid #2A2540, height ~100pt
  - Left: large violet diamond icon (✦) in 24pt #5B4FCF
  - Center: text "Быть услышанным" Inter SemiBold 16pt #F2F0FF, subtitle "Потребность" 12pt #9B97B8
  - Right: edit pencil icon 16pt #9B97B8
  - BENEATH the card: two hint icons — left side red trash icon with label "удалить", right side green check icon with label "подтвердить" — both 11pt, greyed out as ghost hints
  - The card itself is slightly elevated/shadowed (shadow: 0 8px 32px rgba(91,79,207,0.25))
- Below that card (slightly peeking from behind it, shifted 8pt down and 8pt right): another card partially visible — creating a "deck" effect
- SECTION HEADER: "✦ Ценности" — same style as above, 24pt below the deck
- Confirmed values shown as CHIPS/TAGS in a flex-wrap row: pill chips, bg #00C896 at 15% opacity, border 1px solid #00C896, text "#00C896", with check icon left. Show 2–3 chips: "Честность", "Стабильность"
- Bottom CTA: "Продолжить" button, full-width, bg #5B4FCF, height 56pt, radius 100px, BUT with a counter badge on right: "3 осталось" small white text on dark pill

Design: This screen should feel reflective and personal. Dark theme, elegant. The swipeable card is the hero element — it should feel tangible. Gentle violet ambient glow on the active card.

Design tokens: 8pt grid, Inter, radius 20px cards, primary #5B4FCF, accent #00C896, bg #0D0B1A.
---END---
```

### Follow-up: Swipe Left (Delete) State

```
Show the same Personal Code screen but while the user is MID-SWIPE LEFT on the active card. The card is shifted 120pt to the left and rotated -8 degrees. Behind it on the left: a red destructive action indicator — a red circle icon (trash icon, white, 32pt) on a bg that bleeds red (#FF4D6D at 20%) from the left edge. The card has a red overlay tint at 20% opacity. The "deck" card behind becomes fully visible now. Show the hint label "Удалить" in #FF4D6D below-left of the card.
```

---

## ЭКРАН 6 — Принятие Ответственности

### Промпт: Commitment / Locked State (не прокрутил)

```
---START---
Context: CareLink final onboarding step. The user must read a "Responsible Parent Code" manifesto in full before they can proceed. The button is locked until they scroll to the bottom AND check the checkbox. This is intentionally formal and serious — it's a commitment, not just a terms page.

Screen: Responsible Parent Code — LOCKED STATE (user has not scrolled to bottom yet).

Layout:
- Navigation bar: centered "3/3", title below "Кодекс Родителя" Inter SemiBold 17pt #F2F0FF
- Visual header: centered icon of scales of justice or a laurel wreath (outline, 48pt, #5B4FCF) with a subtle pulsing glow ring behind it
- Title: "Кодекс Ответственного Родителя" Inter Bold 22pt #F2F0FF, centered
- Subtitle: "Пожалуйста, прочитайте полностью перед тем как продолжить" 13pt #9B97B8, centered
- SCROLL CONTENT CARD: bg #1A1730, border-radius 20px, border 1px solid #2A2540, height 340pt (fixed, shows ~70% of content):
  - Inside: numbered list items with Inter Regular 14pt #F2F0FF, 24pt line-height:
    "1. Я обязуюсь ставить интересы ребёнка выше личных разногласий."
    "2. Я буду честен в отношении всех договорённостей в реестре."
    "3. Я признаю, что мои действия в приложении фиксируются и неизменяемы."
    (4–6 more items, text fading out toward the bottom)
  - At the BOTTOM of the card: a gradient fade from transparent to #1A1730, signaling more content. A small label with a down arrow "Прокрутите до конца" 11pt #9B97B8 centered
- CHECKBOX ROW (below card): disabled/greyed out — unchecked box icon at 40% opacity, label "Я прочитал и принимаю ответственность" Inter Regular 14pt #9B97B8 at 40% opacity
- CTA BUTTON: full-width, height 56pt, radius 100px, bg #2A2540 (LOCKED/disabled color), text "Я принимаю ответственность" 16pt SemiBold #9B97B8. A small lock icon before the text. NOT interactive-looking.

Design: Formal, intentional, serious but not cold. Dark theme. The locked button should clearly communicate "you must complete the action above first." No bright colors — this moment demands sobriety.

Design tokens: 8pt grid, Inter, radius 20px, primary #5B4FCF, bg #0D0B1A, surface #1A1730, locked color #2A2540.
---END---
```

### Follow-up: Unlocked State (прокрутил и отметил)

```
Show the UNLOCKED STATE of the same Commitment screen. The user has scrolled to the bottom of the manifesto — remove the fade gradient and the scroll hint label, and replace with a green checkmark confirmation "Прочитано" 12pt #00C896 at the bottom of the scroll card. The checkbox is now fully visible and CHECKED (filled violet bg #5B4FCF, white check, border none). The label text is full opacity #F2F0FF. The CTA button is now ACTIVE: background gradient #5B4FCF to #7B6FE8, text is white, no lock icon. Add a subtle violet glow shadow to the button.
```

---

## ЭКРАН 7 — Family Dashboard

### Промпт: Dashboard / Loaded State

```
---START---
Context: CareLink main app screen after full onboarding. This is the daily-use home screen showing family coordination status, upcoming child events, ledger decisions, and finances. User: parent (co-parenting status) checking the app in the morning.

Screen: Family Dashboard — LOADED STATE.

Layout:
- TOP BAR: avatar (36pt circle, gradient initials "АИ") + greeting text "Доброе утро, Александр" Inter SemiBold 17pt #F2F0FF (left-aligned). Right: notification bell icon (24pt #9B97B8) with a red dot badge, settings gear icon (24pt #9B97B8)
- FAMILY STATUS BADGE: full-width row below the greeting. Shows: "Co-Parenting" in a pill (bg #5B4FCF 20% opacity, border 1px #5B4FCF, text #F2F0FF). Right side: "Активна" in #00C896 12pt with a checkmark
- SECTION "Ближайшие события": section header Inter SemiBold 14pt #9B97B8, "Смотреть все" right-aligned link #5B4FCF
  - Horizontal scroll of EVENT CARDS (each 160pt wide, height 90pt, bg #1A1730, radius 16px, border 1px solid #2A2540):
    - Card 1: "Завтра" pill in #00C896, icon book, title "Школа" 14pt Bold, time "8:30" 12pt #9B97B8
    - Card 2: "Пт 28 фев" pill, icon medical cross, title "Врач", time "15:00"
    - Card 3 (partially visible): "Сб 1 мар" pill, icon cake, title "День рождения"
- SECTION "Последние решения": section header same style
  - LEDGER CARD (full-width, bg #1A1730, radius 16px, border 1px solid #2A2540, padding 16pt):
    - Top row: "Поездка к бабушке" Inter SemiBold 15pt #F2F0FF + right: date "22 фев" 12pt #9B97B8
    - Tags row: "Александр" chip (#00C896 bg 15%, border #00C896, 11pt) + "Мария" chip same + "Blockchain" chip (#5B4FCF bg 15%, border #5B4FCF, 11pt)
    - Subtitle: "Договорённость подписана обеими сторонами" 12pt #9B97B8
- SECTION "Финансы":
  - FINANCE CARD (full-width, radius 16px, bg gradient from #1A1730 to #1F1C36, border 1px solid #2A2540):
    - Row: "Общий бюджет" 13pt #9B97B8 left, "45 000 ₽" Inter Bold 18pt #F2F0FF right
    - Progress bar: full-width, height 8pt, radius 100px, bg #2A2540. Filled 62% with gradient #5B4FCF to #00C896
    - Labels: "Потрачено: 27 900 ₽" 11pt #9B97B8 left, "Осталось: 17 100 ₽" 11pt #00C896 right
- BOTTOM TAB BAR: bg #0D0B1A, top border 1px #1A1730. 5 tabs:
  Home (active, #5B4FCF) · Ledger · Plus (FAB, 56pt circle bg #5B4FCF, raised) · Family · Security

Design: Information-dense but breathable. Dark theme. Cards with subtle inner glow. Each section has clear visual hierarchy.

Design tokens: 8pt grid, Inter, radius 16px, primary #5B4FCF, accent #00C896, bg #0D0B1A, surface #1A1730.
---END---
```

### Follow-up: Skeleton Loading State

```
Show the SKELETON LOADING STATE of the same Dashboard. All data sections show animated skeleton placeholders: shimmer rectangles (gradient from #1A1730 to #252140 to #1A1730) that match the size and shape of the real content. The greeting is a skeleton bar (200pt wide, 18pt tall, radius 9px). Event cards are skeleton rectangles. Ledger card is a skeleton block. Finance card progress bar is a dull skeleton. The bottom tab bar is still fully visible. Add a shimmer sweep animation implied by gradient stop positions at 30% and 70%.
```

---

## ЭКРАН 8 — Family Ledger

### Промпт: Ledger / List State

```
---START---
Context: CareLink Family Ledger — a chronological log of all parenting agreements, decisions, and rules. For co-parenting families, entries require crypto signatures from both parties. Users check this to review, add new rules, or verify a decision was made.

Screen: Family Ledger — MAIN LIST STATE with mixed signed/unsigned entries.

Layout:
- TOP BAR: "Семейный Реестр" Inter Bold 20pt #F2F0FF left. Right: "Добавить" button (bg #5B4FCF, radius 100px, height 32pt, horizontal padding 16pt, white text 13pt SemiBold)
- FILTER CHIPS ROW (horizontal scroll): pill chips height 32pt:
  - "Все" (selected, bg #5B4FCF, white text)
  - "Договор" "Решение" "Финансы" "Правила" (unselected, bg #1A1730, border 1px #2A2540, #9B97B8 text)
- DATE HEADER: "22 февраля 2025" centered, Inter Regular 12pt #9B97B8 with decorative lines on each side
- LEDGER ENTRY CARD 1 (full-width, bg #1A1730, radius 16px, border 1px solid #2A2540, padding 16pt):
  - TOP ROW: lock icon (22pt) + title "Поездка к бабушке" Inter SemiBold 15pt #F2F0FF + right: "22 фев" 12pt #9B97B8
  - SIGNATURE ROW: two signature chips:
    - "Алекс" (pill, bg #00C896 15% opacity, border 1px #00C896, text #00C896, checkmark left, 12pt)
    - "Мария" (same)
  - BLOCKCHAIN BADGE: small pill "Подписано в blockchain" bg #5B4FCF 15%, border 1px #5B4FCF, text #9B97B8, 11pt, chain icon left
  - Bottom: "Просмотреть детали" 12pt #5B4FCF link with arrow
- DATE HEADER: "18 февраля 2025"
- LEDGER ENTRY CARD 2: similar but PENDING:
  - Calendar icon, title "Режим сна Никиты", date "18 фев"
  - ONE signature chip: "Алекс" in #00C896
  - PENDING CHIP: "Ожидает подписи Марии" bg #FF9F43 15%, border #FF9F43, text #FF9F43, 12pt, clock icon
- BOTTOM TAB BAR: Ledger tab active

Design: Audit log aesthetic — official, organized, trustworthy. Timeline structure should feel immutable and credible.

Design tokens: 8pt grid, Inter, radius 16px, primary #5B4FCF, accent #00C896, warning #FF9F43, bg #0D0B1A.
---END---
```

### Follow-up: Add Rule Bottom Sheet (Web3 signing required)

```
Show a BOTTOM SHEET overlaying the Ledger screen. The sheet covers 75% of screen height. bg #1A1730, top border-radius 24px, drag handle bar (40pt wide, 4pt tall, #2A2540, centered top). Title: "Новое правило" Inter Bold 18pt #F2F0FF. Form inside:
- Text input: "Название правила..." placeholder, bg #0D0B1A, radius 12px, height 52pt, border 1px #2A2540, focused border #5B4FCF
- Multiline input: "Описание..." same style, height 88pt
- Category selector row: "Категория: Выбрать" bg #0D0B1A, radius 12px, height 52pt, right chevron
- SECURITY NOTICE CARD: bg rgba(91,79,207,0.1), border 1.5px solid #5B4FCF, radius 12px, padding 12pt:
  Chain icon left. Text "Статус Co-Parenting — потребуется крипто-подпись обоих родителей" 13pt #9B97B8, "крипто-подпись" in #5B4FCF SemiBold
- Two buttons row: "Отменить" (outline, border #2A2540, text #9B97B8, 48%) · "Подписать и добавить" (bg #5B4FCF, white, 48%), both height 52pt radius 100px
```

---

## ЭКРАН 9 — Family Settings & Invite

### Промпт: Family Settings / Default State

```
---START---
Context: CareLink Family Settings screen. Shows family members and their roles. A key RBAC rule: users with role "child" CANNOT see the invite button — it is hidden entirely. The invite generates a secure deep link.

Screen: Family Settings — DEFAULT STATE (viewed by a parent).

Layout:
- TOP BAR: back chevron left (#9B97B8). Title "Настройки Семьи" Inter SemiBold 17pt #F2F0FF.
- FAMILY TYPE CARD (full-width, bg #1A1730, radius 16px, border 1px solid #2A2540, 16pt padding):
  - Left: family icon, label "Тип семьи" 14pt #9B97B8
  - Right: pill selector "Co-Parenting" bg #5B4FCF 20%, border 1px #5B4FCF, text #F2F0FF, chevron icon
  - Below: "Статус: Активна" 12pt #00C896 with checkmark
- SECTION HEADER: "Участники" Inter SemiBold 14pt #9B97B8 uppercase, count "3" in small violet pill right
- MEMBERS LIST (vertical stack, each row height 64pt, dividers 1px #2A2540):
  - Row 1: 40pt avatar circle (violet gradient "А"), "Александр" Inter SemiBold 15pt #F2F0FF, subtitle "Вы · Родитель" 12pt #9B97B8, role badge "Родитель" (bg #5B4FCF 20%, border #5B4FCF, 11pt)
  - Row 2: avatar "М" teal gradient, "Мария", subtitle "Родитель", same badge
  - Row 3: avatar "Н" orange gradient, "Никита", subtitle "Ребёнок · 8 лет", badge "Ребёнок" (bg #FF9F43 15%, border #FF9F43, 11pt orange text)
- INVITE SECTION (visible, parent only): Card, bg #1A1730, radius 16px, border 1.5px dashed #5B4FCF, padding 20pt:
  - Mail icon (28pt, #5B4FCF)
  - Title "Пригласить участника" Inter SemiBold 16pt #F2F0FF
  - Subtitle "Ссылка действует 48 часов · Только 1 использование" 12pt #9B97B8
  - Button: "Создать ссылку-приглашение" full-width, bg #5B4FCF, height 52pt, radius 100px, white 15pt SemiBold

Design: Administrative settings feel. Dark theme. Role badges clearly communicate authority.

Design tokens: 8pt grid, Inter, radius 16px, primary #5B4FCF, accent #00C896, warning #FF9F43, bg #0D0B1A.
---END---
```

### Follow-up: Child Role View (invite hidden)

```
Show the CHILD ROLE VIEW of the same Family Settings screen (user is "Никита", role: child). Changes from parent view:
- Remove the invite card entirely, no empty gap where it was
- "Никита" row in member list shows "Вы · Ребёнок" subtitle and the row has a subtle teal accent
- Add a small crown icon next to Александр's row indicating admin/owner
- The "Тип семьи" row is READ-ONLY — remove the dropdown chevron, show "Co-Parenting" as plain #F2F0FF static text with no tappable affordance, no border highlight
- All other elements identical. Keep dark theme.
```

---

## ЭКРАН 10 — Security & Sessions

### Промпт: Sessions / Loaded State

```
---START---
Context: CareLink Security and Privacy screen. Users can see all active sessions (devices), terminate others remotely, and log out. The most security-sensitive screen — design should inspire confidence and control.

Screen: Security and Privacy — SESSIONS LOADED STATE.

Layout:
- TOP BAR: back chevron, title "Безопасность" Inter SemiBold 17pt #F2F0FF
- SECTION HEADER: "Активные сессии" + count badge "2" (violet pill)
- SESSION CARD 1 — CURRENT DEVICE (bg #1A1730, radius 16px, border 1.5px solid #00C896, padding 16pt):
  - LEFT: phone icon (32pt, circle bg #00C896 15%)
  - CENTER: "iPhone 14 Pro" Inter SemiBold 15pt #F2F0FF, subtitle "Сейчас · Москва" 12pt #9B97B8
  - RIGHT: badge pill "Текущая" bg #00C896 20%, border #00C896, text #00C896, 11pt SemiBold
  - Below: small text "Привязан к кошельку 0x4a...f9" 11pt #9B97B8 (shortened wallet address)
- SESSION CARD 2 — OTHER DEVICE (bg #1A1730, radius 16px, border 1px solid #2A2540, padding 16pt):
  - LEFT: laptop icon (32pt, circle bg #5B4FCF 15%)
  - CENTER: "Chrome · MacBook Pro" 15pt SemiBold #F2F0FF, subtitle "2 часа назад · Москва, RU" 12pt #9B97B8
  - RIGHT: "Завершить" button (height 28pt, border 1px solid #FF4D6D, radius 100px, text #FF4D6D, 12pt)
- DANGER ZONE SECTION HEADER: "Опасная зона" with a thin divider line
- TERMINATE ALL CARD (full-width, bg rgba(255,77,109,0.05), border 1.5px solid #FF4D6D, radius 16px, padding 16pt):
  - LEFT: warning triangle icon 24pt #FF4D6D
  - CENTER: "Завершить все другие сессии" Inter SemiBold 15pt #FF4D6D, subtitle "Все устройства кроме текущего будут выведены" 12pt #9B97B8
  - RIGHT: chevron right #FF4D6D
- Below: "Выйти из аккаунта" full-width button, bg transparent, border 1px solid #2A2540, radius 100px, height 52pt, text "Выйти" 16pt #9B97B8
- BOTTOM TAB BAR: Security tab active

Design: Security-focused, clinical, trustworthy. Current session highlighted green as safe. Danger zone clearly delineated — serious but not alarming.

Design tokens: 8pt grid, Inter, radius 16px, primary #5B4FCF, success #00C896, danger #FF4D6D, bg #0D0B1A.
---END---
```

### Follow-up: Confirmation Dialog State

```
Show a CONFIRMATION MODAL DIALOG overlaying the Security screen. Background dimmed (#0D0B1A at 85%). In center: floating card (bg #1A1730, radius 24px, shadow 0 20px 60px rgba(0,0,0,0.6), padding 28pt, width 320pt):
- Top: warning icon (48pt circle, bg #FF4D6D 15%, icon #FF4D6D)
- Title: "Завершить все сессии?" Inter Bold 20pt #F2F0FF, centered
- Body: "Все устройства, кроме текущего iPhone 14 Pro, будут немедленно выведены из аккаунта." 14pt #9B97B8 centered
- Two buttons stacked:
  - "Завершить все" full-width, bg #FF4D6D, height 52pt, radius 100px, white 16pt SemiBold
  - "Отменить" full-width, bg transparent, border 1px #2A2540, height 52pt, radius 100px, text #9B97B8
```

---

## БОНУС: Универсальные Follow-up промпты

### Применение единого фирменного стиля

```
Refine the previous design to strictly follow these brand tokens:
Background: #0D0B1A (dark navy). Surface cards: #1A1730. Borders: #2A2540. Primary: #5B4FCF (deep violet) with gradient to #7B6FE8 for CTAs. Accent/success: #00C896 (emerald). Warning: #FF9F43 (amber). Danger: #FF4D6D (red). Primary text: #F2F0FF. Secondary text: #9B97B8. Font: Inter (Regular 14pt body, SemiBold 15–17pt titles, Bold 20–26pt headings). All interactive buttons: border-radius 100px, height 52–56pt. All cards: border-radius 16–20px, border 1px solid #2A2540. Grid: 8pt, horizontal padding 20pt, section gap 24pt. Keep dark theme throughout. No white backgrounds anywhere.
```

### Адаптация под Android Material You

```
Now adapt this screen for Android Material You design language while keeping the CareLink color tokens. Use Material 3 components: NavigationBar at bottom, TopAppBar, Cards with M3 elevation, FAB (ExtendedFloatingActionButton). Apply dynamic color with the same violet primary (#5B4FCF as seed color). Use Roboto instead of Inter. Maintain dark theme with M3 dark surface colors (surface: #1C1B1F equivalent mapped to #1A1730).
```

### Добавление micro-interactions подсказок

```
Annotate the current screen design with interaction notes and micro-animation hints as labeled callouts on the side. For each interactive element, add a small annotation describing: 1) tap/swipe gesture type, 2) animation (e.g. "spring scale 0.95 on press"), 3) feedback (haptic light/medium/heavy). Use thin leader lines and small label boxes. Keep the main design untouched.
```