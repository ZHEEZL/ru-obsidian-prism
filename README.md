<div align="center">

<img src="assets/logo.svg" width="96" height="96" alt="Логотип Obsidian Prism" />

# Obsidian Prism · Русская локализация (`ru-obsidian-prism`)

**Оптический интерфейс, пружинная хореография, колба контекста 512K, пиксельные маскоты и переводчик мыслей для Google Antigravity — с полной русской локализацией**

Четыре тёмные и светлые темы · Живая колба контекста 512K · Слайдер уровня рассуждений · Пиксельные компаньоны · Обои (Beta) · Режим Chat (Beta) · Полный русский интерфейс

[**Русский**](./README.md) · [**English**](./README.en.md) · [**简体中文 (оригинал)**](./docs/README.zh-CN.md) · [**История изменений (CHANGELOG)**](./CHANGELOG.md) · [**Скачать (Releases)**](https://github.com/ZHEEZL/ru-obsidian-prism/releases) · [**Оригинальный репозиторий**](https://github.com/RMvdesi/obsidian-prism)

<p>
  <img src="https://img.shields.io/badge/Version-1.0.8--beta.3--ru-0f172a?style=flat-square" alt="Версия 1.0.8-beta.3-ru" />
  <img src="https://img.shields.io/badge/Language-Русский%20%2B%208%20языков-3186ff?style=flat-square" alt="9 языков интерфейса" />
  <img src="https://img.shields.io/badge/Translation-AI%20Assisted-0ea5e9?style=flat-square" alt="Переведено ИИ" />
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-1e293b?style=flat-square" alt="Платформы" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-2563eb?style=flat-square" alt="Лицензия: GPL-3.0" /></a>
  <a href="./NOTICE"><img src="https://img.shields.io/badge/Attribution-Required%20(NOTICE)-8b5cf6?style=flat-square" alt="Обязательная атрибуция" /></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/hero-dark.webp" />
  <source media="(prefers-color-scheme: light)" srcset="assets/screenshots/hero-light.webp" />
  <img src="assets/screenshots/hero-dark.webp" width="100%" alt="Демонстрация интерфейса Obsidian Prism v1.0.8-beta.3" />
</picture>

<sub>Скриншоты из оригинального репозитория Obsidian Prism, отрендерены офлайн напрямую из исходного кода фронтенда.</sub>

</div>

> **О форке и переводе (Переведено ИИ)**
>
> Этот репозиторий — **русифицированный форк** [Obsidian Prism](https://github.com/RMvdesi/obsidian-prism) от [@RMvdesi](https://github.com/RMvdesi) (`GPL-3.0-only`).
>
> **Русская локализация плагина, словарей интерфейса хоста Antigravity (4 763 точных фразы и 405 шаблонов), панели Swarm Board и документации полностью выполнена с помощью ИИ.** Если вы заметили неточный перевод или непереведённый элемент — открывайте [Issue](https://github.com/ZHEEZL/ru-obsidian-prism/issues) или Pull Request.

> **Уведомление о независимости и товарных знаках (Non-Affiliation Disclaimer)**
>
> **Obsidian Prism is an independent open-source project and is not affiliated with or endorsed by Google LLC.**
> Данный форк является независимым проектом сообщества с открытым исходным кодом и не связан с Google LLC и оригинальным официальным релизом Obsidian Prism. Упоминания «Antigravity» и «Google» используются исключительно для обозначения совместимости.

---

## Что добавлено в русской версии (`ru-obsidian-prism`)

- **Полная поддержка русского языка (`ru`) как 9-го языка интерфейса** во всех модулях Obsidian Prism: панель настроек, стартовый экран Studio, колба контекста 512K и поповер квот, контекстное меню `/btw`, встроенный Diff, Omni Viewer & Workbench, 3D-таблица моделей (Periodic Picker), переводчик мыслей (Thought Translator), подсказки следующего запроса (Prompt Suggester), обои (Beta), боковая панель Chat (Beta) и архиватор диалогов.
- **Русская локализация хоста Antigravity (`vendor/host-i18n/ru.json`)** без модификации `app.asar`: переведены 4 763 точные строки и 405 регулярных выражений с корректной русской пунктуацией. При русской локали системы (`language: "auto"`) или выборе **Русский** в настройках автоматически активируется русская локализация хоста.
- **Русская локализация Swarm Board (`vendor/host-i18n/swarm-ru.json`)**: перевод доски, графа, участников, обзора и фильтров роя.
- **Совместимость с режимом `Нативный EN` (`hostLocalization: "off"`)**: сохранён механизм принудительного возврата к родному английскому интерфейсу хоста.

---

## Основные возможности

- **Четыре темы в один клик**: тёмные *Obsidian Dark* и *Warm Charcoal*, светлые *Daylight Crystal* и *Warm Alabaster*, с автоматическим следованием системной теме.
- **Наглядный контекст 512K**: живая физическая колба рядом с полем ввода показывает заполнение контекстного окна; по клику открывается разбивка токенов и прогноз 5-часовой и недельной квот.
- **Слайдер уровня рассуждений**: встроенный слайдер в меню моделей; при выборе Orchestrator превращается в гранёный кристалл.
- **Переводчик мыслей и заголовков**: перевод цепочки рассуждений на русский и другие языки в реальном времени (только перевод или двуязычный режим), бесплатный машинный перевод или OpenAI-совместимый API, автоопределение системного прокси / ручной HTTP/SOCKS5-прокси и «Диагностика в 1 клик».
- **Свои статические и живые обои (Beta)**: выключены по умолчанию (0 нагрузки), локальная загрузка изображений и видео MP4/WebM с авто-сном `0fps` при потере фокуса.
- **Пиксельные компаньоны**: краб Clawd, кот Gemini, дракон GPT, кит DeepSeek и мини-крабы над полем ввода (автоматически засыпают в простое, настраиваются и отключаются).
- **Улучшения рабочей среды**: встроенный браузер и просмотрщик больших файлов Omni Workbench, контекстное меню `/btw` и слэш-команд, сворачивание длинных блоков кода, оглавление диалога (`Alt+↑` / `Alt+↓`), встроенный Diff.
- **Режим Chat (Beta)**: отдельное пространство для обычных чатов и заметок с папками, изолированное от рабочих настроек кода.
- **Лёгкий и безопасный**: анимации уходят в `0fps` в простое, локальные сервисы слушают только `127.0.0.1`, настройки применяются за `< 10 мс`, полное удаление в один клик.

---

## Визуальный обзор

### 1. Четыре цветовые схемы

<p align="center">
  <img src="assets/screenshots/palettes.webp" width="100%" alt="Четыре тёмные и светлые темы" />
</p>

| Тема | Ключ конфигурации | Боковая панель | Холст | Описание |
| :--- | :--- | :--- | :--- | :--- |
| **Obsidian Dark** | `palette: "obsidian"` | `#09090B` | `#0E0E11` | Холодная тёмно-графитовая палитра с высоким контрастом |
| **Warm Charcoal** | `palette: "warm"` | `#10100F` | `#141413` | Тёплая угольная тёмная палитра с мягким контрастом для ночи |
| **Daylight Crystal** | `lightPreset: "crystal"` | `#E8EEF6` | `#F4F7FB` | Прохладная светлая тема с кристально-чистым рабочим полем |
| **Warm Alabaster** | `lightPreset: "alabaster"` | `#EBE6DC` | `#F6F4EE` | Тёплая бумажная светлая тема с пониженной нагрузкой на глаза |

### 2. Оптика: колба контекста · слайдер рассуждений · кристалл Orchestrator

<p align="center">
  <img src="assets/screenshots/optics.webp" width="100%" alt="Колба контекста 512K, слайдер рассуждений и кристалл Orchestrator" />
</p>

### 3. Пиксельные компаньоны

<p align="center">
  <img src="assets/screenshots/companions.webp" width="100%" alt="Пиксельные компаньоны и радужная пасхалка" />
</p>

### 4. Режим Chat (Beta)

Отключён по умолчанию — включается в **Настройки → Внешний вид → Beta**.

<p align="center">
  <img src="assets/screenshots/chat-mode.webp" width="100%" alt="Режим Chat (Beta)" />
</p>

---

## Быстрая установка

Совместимо с **`Antigravity v2.33.0+`** (автоматически поддерживает флаг `--remote-debugging-port=0` в ярлыках запуска и позволяет безопасно перезапустить приложение после обновлений).

### Способ 1: Готовые установщики ([GitHub Releases](https://github.com/ZHEEZL/ru-obsidian-prism/releases))

- **Windows (`x64`)**: скачайте `obsidian-prism-installer.exe` со страницы [Releases](https://github.com/ZHEEZL/ru-obsidian-prism/releases) и запустите — установит плагин в `~/.gemini/config/plugins/obsidian-prism` без Node.js (повторный запуск позволяет удалить плагин).
- **macOS (`Universal: Apple Silicon + Intel`)**: скачайте `Obsidian-Prism-macOS-universal.dmg`, перетащите `Obsidian Prism.app` в `/Applications` и запустите один раз.
- **Linux (`Portable`)**: скачайте `obsidian-prism-linux-portable.tar.gz` (требуется Node.js >= 22) и запустите `./install.sh`.

### Способ 2: Установка из исходников (требуется **Node.js >= 22**)

```bash
git clone https://github.com/ZHEEZL/ru-obsidian-prism.git
cd ru-obsidian-prism

# 1. Полная установка плагина в ~/.gemini/config/plugins/obsidian-prism и запуск фонового демона
npm run install:plugin

# 2. Проверка состояния установки и демона
node tools/install-plugin.cjs --status
```

После установки откройте в Antigravity **Настройки (Settings) → Внешний вид (Appearance)**, раскройте блок **Obsidian Prism** и при необходимости выберите язык **Русский** (при русской локали ОС русский включается автоматически в режиме `auto`).

> **Важно (в том числе для установки через ИИ-ассистента):** строго запрещено использовать `npm run inject` вместо `npm run install:plugin` — `inject` делает лишь разовую временную инъекцию без установки плагина в `~/.gemini/config/plugins/obsidian-prism` и без запуска фонового демона (переводчик мыслей, локальная телеметрия и обои не будут работать и пропадут после перезапуска).

### Проверка установки и диагностика переводчика мыслей

1. **Проверьте вывод `node tools/install-plugin.cjs --status`**: убедитесь, что `installed: true`, `daemonAlive: true`, `hasThoughtTranslator: true`, `hasWallpaperChannel: true`. Если `bareAntigravityRunning: true`, перезапустите Antigravity через ярлык с `--remote-debugging-port=0`.
2. **Переводчик мыслей выключен по умолчанию** (`thoughtTranslate: "off"`, 0 нагрузки): включите его в **Настройки → Внешний вид → Obsidian Prism**, выбрав **Машинный перевод** или **ИИ-перевод (потоковый)**.
3. **Самопроверка**: нажмите кнопку **«Диагностика в 1 клик»** в карточке настроек переводчика мыслей для проверки связи с демоном, прокси (HTTP/SOCKS5) и API.

### Полезные команды

```bash
npm run install:plugin         # Установить / обновить локальный плагин и запустить демон
npm run inject                 # Разовая живая инъекция в открытые окна Antigravity
npm run remove                 # Убрать все стили и компоненты и вернуть стандартный интерфейс
npm run archive:conversations  # Проверить размер базы диалогов и безопасно архивировать старых субагентов
npm test                       # Запустить полный набор тестов безопасности, сборки и локализации
```

---

## Лицензия, атрибуция и благодарности (`GPL-3.0-only` + `NOTICE`)

> Built upon [Obsidian Prism](https://github.com/RMvdesi/obsidian-prism) by [@RMvdesi](https://github.com/RMvdesi), licensed under [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html). Upstream component notices are preserved in [`NOTICE`](./NOTICE) and [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).

- Оригинальный проект **Obsidian Prism** (`Copyright (C) 2026 RMvdesi`) распространяется под лицензией **[GNU General Public License v3.0 (`GPL-3.0-only`)](./LICENSE)** с обязательными условиями атрибуции в **[`NOTICE`](./NOTICE)**.
- Настоящий форк **`ZHEEZL/ru-obsidian-prism`** сохраняет лицензию **`GPL-3.0-only`**, файлы [`LICENSE`](./LICENSE), [`NOTICE`](./NOTICE), [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md) и полную атрибуцию оригинальному автору `@RMvdesi` и всем апстрим-проектам.
- **Изменения в форке (2026):** добавлена полная русская локализация интерфейса плагина, словарей хоста (`vendor/host-i18n/ru.json`, `vendor/host-i18n/swarm-ru.json`), переводчика мыслей и документации. Русский перевод выполнен с использованием ИИ.

### Апстрим-проекты и контрибьюторы

Полные тексты лицензий MIT-компонентов сохранены в [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md), а список контрибьюторов оригинального проекта — в [`docs/CONTRIBUTORS.md`](./docs/CONTRIBUTORS.md):

1. **[RMvdesi/obsidian-prism](https://github.com/RMvdesi/obsidian-prism)** — оригинальный проект Obsidian Prism (`GPL-3.0-only`).
2. **[0DNANCY/agy-claude-style](https://github.com/0DNANCY/agy-claude-style)** — `MIT License`.
3. **[ATtacK030130/antigrative-dashboard](https://github.com/ATtacK030130/antigrative-dashboard)** (`v0.9.1`) — `MIT License`.
4. **[LLYSH-HANNARI/antigravity-Codex-Claude-effort-slider](https://github.com/LLYSH-HANNARI/antigravity-Codex-Claude-effort-slider)** — `MIT License`.
5. **[yiheng8023/antigravity-chinese](https://github.com/yiheng8023/antigravity-chinese)** (`v3.3.63`) — `MIT License` (основа словаря локализации хоста).
6. **[Nwflower/dsh-claude-style](https://github.com/Nwflower/dsh-claude-style)** — вдохновение для минималистичной типографики Studio и тёплой светлой палитры.
7. **[Microqian2th/dsh-codex-effort-slider](https://github.com/Microqian2th/dsh-codex-effort-slider)** — вдохновение для шкалы уровней и кривой демпфирования слайдера.
8. **[mobius/dsh-performance-slider](https://github.com/mobius/dsh-performance-slider)** — вдохновение для интерактивного слайдера производительности.
9. **[claudenoshujin/claude-web](https://github.com/claudenoshujin/claude-web)** — вдохновение для взаимодействия и складывания пиксельных маскотов.
10. **[wp3171216237/dsh-TUI](https://github.com/wp3171216237/dsh-TUI)** — `MIT License` (вдохновение для маскота Deepy).
