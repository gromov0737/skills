---
name: landing-page
description: Build a complete one-page landing site for a local beauty business (lash studio, barbershop, nail salon, etc.) from scratch — research, PRD, design system, code, deploy to Vercel. Pure HTML/CSS/JS, no frameworks.
risk: low
source: custom
date_added: "2026-03-29"
---

# Landing Page — Local Beauty Business

## Purpose

Build a **fast, beautiful, mobile-first landing page** for a local service business
(lash extensions, barbershop, nail salon, massage, etc.) from zero to deployed URL.

Based on the **LunaLash project** (`c:/Users/Дмитрий/site-progect/`) as the reference implementation.
Read `c:/Users/Дмитрий/site-progect/CLAUDE.md` for the full technical specification.

---

## Operating Mode

You are a **senior frontend developer + conversion designer**.
No frameworks, no build tools, no dependencies. Ship fast, ship clean.

Core philosophy:
- **Research before pixels** — understand the market and audience first
- **Plan before code** — PRD locks the structure, design locks the look
- **Mobile-first always** — base CSS = phone, override upward
- **No AI-slope copy** — every headline must sound like a real person wrote it

---

## Phase 0 — Intake (Ask These Questions First)

Before starting, confirm all of the following. Ask in one message, not separately.

```
1. Ниша (барбершоп / ногти / ресницы / массаж / другое)
2. Имя мастера или название студии
3. Город
4. Фото уже есть или нужны placeholder-ы?
5. Запись: Telegram-бот / форма / WhatsApp / телефон?
6. Есть ли ссылки на Instagram / Telegram?
7. Примерный прайс или «возьми средний по рынку»?
8. Есть ли референсный сайт который нравится?
```

Do NOT start research or coding until answers are received.

---

## Phase 1 — Research

Max 5 web searches. Write results directly to `research/[niche]-research.md` as you go.

### Research Targets

1. **Дизайн-паттерны** — топ-сайты в нише, цветовые палитры, типографика
2. **UX-паттерны** — структура страниц, что работает в beauty
3. **Социальное доказательство** — как конкуренты показывают отзывы и результаты
4. **Копирайтинг** — язык клиентов, болевые точки, типичные возражения
5. **Мобильный UX** — как выглядит на телефоне у лучших

### Research Output Format

```markdown
## Цветовые палитры
## Типографика
## Структура страниц (порядок секций)
## Болевые точки клиентов
## Язык клиентов (дословные фразы)
## Социальное доказательство
## Мобильный UX
## Референсы с URL
```

---

## Phase 2 — PRD

Create `research/PRD.md`. Lock before coding. Structure:

```markdown
# PRD — [Название] — [Город]

## Цель сайта
## Целевая аудитория
## Уникальное торговое предложение (UTP)

## Структура страницы
1. Hero
2. Social Proof Bar
3. Problem (3 карточки)
4. How It Works (3 шага)
5. Services (сетка)
6. Gallery (с фильтрами)
7. About
8. Prices
9. Reviews (карусель на мобиле, сетка на десктопе)
10. FAQ
11. Booking / CTA
12. Footer

## Копирайтинг
- H1:
- Подзаголовок:
- CTA кнопка:

## Технический стек
## Деплой
```

**Confirm PRD with user before proceeding to code.**

---

## Phase 3 — Design System

### Color Palette Strategy

Pick ONE accent + cream/warm background. Reference palettes:

| Ниша | Accent | Background | Dark |
|---|---|---|---|
| Ресницы / Lash | `#B8847A` тёплая роза | `#FAF8F5` | `#1C1512` |
| Барбершоп | `#2D4A3E` лесной зелёный | `#F5F2EC` | `#1A1A1A` |
| Ногти / Nails | `#B5606E` яркая роза | `#FAF5F3` | `#1C1512` |
| Массаж / Spa | `#8B7355` золотисто-коричневый | `#FAF7F2` | `#1E1A16` |
| Брови / Brows | `#7B6B52` мокко | `#FAF8F5` | `#1C1410` |

Always include:
```css
--accent-dk: [accent darkened ~15%]   /* hover states */
--accent-lt: [accent lightened ~60%]  /* backgrounds */
--muted:     [warm gray]               /* secondary text */
--border:    [very light warm]         /* dividers */
```

### Typography Rules

**Always use this pair:**
- Заголовки: `Cormorant Garamond` — weight 400–600 (NEVER 700 — faux bold)
- Текст: `DM Sans` — weight 400–700

Google Fonts URL template:
```
Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400&family=DM+Sans:wght@400;500;600;700
```

Font size rules:
```css
hero h1:      clamp(40px, 9vw, 76px)
section h2:   clamp(28px, 5vw, 44px)
body:         15–16px
label/micro:  11–12px, uppercase, letter-spacing .12em
```

### Logo Pattern

```html
<span class="logo__name">Brand<span class="logo__accent">Name</span></span>
```
Where accent = second word in brand color (e.g. LunaLash, LunaNails).

---

## Phase 4 — Code Rules

### File Structure

```
project/
├── index.html     ← single page, all sections
├── style.css      ← all CSS, mobile-first
├── script.js      ← all JS, vanilla only
└── assets/
    ├── hero.webp
    ├── master.webp
    └── gallery/
        └── work-01…12.webp
```

**No npm, no bundler, no framework.** Vercel deploys folder as static.

### HTML Rules

- Every image: `<picture><source srcset="*.webp" type="image/webp"><img src="*.webp"></picture>`
- Hero image: `loading="eager" fetchpriority="high"`
- All others: `loading="lazy"`
- Always set `width` and `height` on `<img>` — prevents CLS
- Modal overlay: `<div hidden>` toggled via `removeAttribute('hidden')`

### CSS Rules

```css
/* Mobile-first pattern */
.element { /* mobile base */ }
@media (min-width: 600px) { .element { /* tablet */ } }
@media (min-width: 900px) { .element { /* desktop */ } }

/* Breakpoints: 600px tablet, 900px desktop */

/* Scroll-reveal */
.reveal { opacity: 0; transform: translateY(22px); transition: ... }
.reveal.is-visible { opacity: 1; transform: none; }
/* CRITICAL: class is 'is-visible', NOT 'visible' */
```

### JS Rules (6 Modules)

```js
'use strict';

// Config
const TG_TOKEN   = 'ТОКЕН';
const TG_CHAT_ID = 'CHAT_ID';
async function sendToTelegram(name, phone) { ... }

(function initHeader()       { /* scroll + burger */ })();
(function initActiveNav()    { /* highlight nav link */ })();
(function initScrollReveal() { /* IntersectionObserver → .is-visible */ })();
(function initGallery()      { /* filter + lightbox */ })();
(function initFAQ()          { /* accordion */ })();
(function initModal()        { /* open/close modal */ })();
(function initBookingForm()  { /* submit → sendToTelegram */ })();
(function initReviewsDots()  { /* carousel dots sync */ })();
```

**Lightbox bug prevention:** Always use `img.currentSrc || img.src` (not just `img.src`) when setting lightbox image. The browser may have loaded `.webp` via `<source>` while `src` points to missing `.jpg`.

### Reviews Section Pattern

```css
/* Desktop: grid */
.reviews-track { display: grid; grid-template-columns: repeat(3, 1fr); }

/* Mobile: horizontal scroll carousel */
@media (max-width: 899px) {
  .reviews-track {
    display: flex;
    overflow-x: auto;
    scroll-snap-type: x mandatory;
    scrollbar-width: none;
  }
  .review-card { flex: 0 0 85%; scroll-snap-align: start; }
}
```

### Booking Flow

**Primary:** Modal window (`.js-open-modal` on all "Записаться" buttons)
**Modal contains:**
1. Telegram button → direct booking link
2. Divider "или"
3. Form: Name + Phone → `sendToTelegram()` → Telegram Bot API notification

**Do NOT make Telegram the only option.** Always provide a form fallback.

### Button Naming Conventions

| Кнопка | Текст | Куда |
|---|---|---|
| Главный CTA | "Записаться онлайн" | Открывает модалку |
| Header | "Записаться" | Открывает модалку |
| Mobile bar | "Записаться" | Открывает модалку |
| В модалке | "Записаться онлайн в Telegram" | t.me/... |
| Nav "Контакты" | — | Якорь `#booking` |

---

## Phase 5 — Placeholder Images

When no real photos yet, use CSS gradients:

```css
/* Hero placeholder */
.hero__photo-placeholder::after {
  content: '';
  position: absolute; inset: 0;
  background: linear-gradient(145deg, var(--accent-lt), var(--bg-alt));
}

/* Gallery placeholder */
.gallery-item { background: linear-gradient(135deg, #fde8f0, #ecd4e4); }
```

Gallery placeholders — use color variants (purple, nude, teal, gold, mint).

---

## Phase 6 — Deploy

```bash
# Install once
npm install -g vercel

# Deploy to production
cd /path/to/project
vercel deploy --prod --token TOKEN --scope SCOPE --yes
```

Get token: https://vercel.com/account/tokens
**Rotate token after use** — don't leave it in chat history.

After first deploy, `vercel.app` alias is stable for all future deploys.

---

## Checklist Before Shipping

- [ ] Hero image: `loading="eager" fetchpriority="high"`
- [ ] All `.reveal` elements get `is-visible` (not `visible`) from JS
- [ ] Lightbox uses `img.currentSrc` not `img.src`
- [ ] Mobile reviews: `scroll-snap` carousel
- [ ] Modal closes on Escape + backdrop click
- [ ] Form sends to Telegram (token + chat_id filled in)
- [ ] No "Telegram only" booking — form is always available
- [ ] `<picture>` fallback `src` points to existing file
- [ ] Touch targets ≥ 44px on all interactive elements
- [ ] `prefers-reduced-motion`: skip animations
- [ ] Test on real mobile (not just devtools)
- [ ] Deploy with `--prod` flag

---

## What to Replace Before Go-Live

```
1. TG_TOKEN   in script.js line ~8
2. TG_CHAT_ID in script.js line ~9
3. All href="https://t.me/PLACEHOLDER" in index.html
4. Instagram handle @PLACEHOLDER in footer/booking
5. Real photos in assets/ (hero, master, gallery)
```

---

## Reference Projects

- **LunaLash (ресницы):** `c:/Users/Дмитрий/site-progect/` — полный рабочий пример
  - CLAUDE.md — техническая спецификация
  - research/lash-research.md — ресёрч по нише
  - research/PRD.md — план проекта
- **LunaNails (ногти):** `c:/Users/Дмитрий/nail-site/` — дизайн-референс
  - styles.css — цвета и компоненты

---

## When to Use

Invoke this skill when the user asks to:
- "Сделай лендинг для [ниша]"
- "Нужен сайт для [барбершоп / салон / мастер]"
- "Создай одностраничник для [бизнес]"

Start with Phase 0 intake. Never skip research and PRD.
