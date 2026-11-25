# AI Models Efficiency & Quality Diagram (`aa-diagram`)

Interactive scatter-plot comparison of LLM quality, task cost, speed, token efficiency, and subscription economics based on Artificial Analysis benchmarks.

**Live GitHub Pages:** https://spivanm.github.io/aa-diagram/

---

## English

### Overview
- **Interactive Visualization**: Compare models across Quality (Universal Index, Engineering Index, Strategy & Ops), Cost per Task, Speed, Output Tokens, and Subscription Tiers (`API`, `$20`, `$100`, `$200`).
- **Bilingual UI**: Built-in `RU` / `EN` switcher and dark/light theme support.
- **Standalone & Zero-Backend**: Runs directly from `index.html` or `aa-diagram.html` with embedded data and structured JSON (`data/models.json`).

### Local Viewing
1. Clone the repository:
   ```bash
   git clone https://github.com/SpIvanM/aa-diagram.git
   cd aa-diagram
   ```
2. Open `index.html` (or `aa-diagram.html`) directly in any modern browser, or serve locally:
   ```bash
   python3 -m http.server 8080
   ```

### Automated Update Architecture
- `data/models.json`: Canonical normalized model dataset (`schema_version`, `updated_at`, `source`, `models[]`).
- `data/model-id-aliases.json`: Deterministic canonical slug and alias mapping for cross-run model matching.
- `versions/`: Dated HTML snapshots preserved as historical archive.
- `.github/workflows/pages.yml`: Minimal-permission GitHub Actions workflow deploying `main` to GitHub Pages.
- Automated updates are pushed by a dedicated repo-scoped bot account (see [BOT_ONBOARDING.md](./BOT_ONBOARDING.md)).

### Data Attribution & License
- Benchmark metrics are attributed to [Artificial Analysis](https://artificialanalysis.ai/).
- Code and visualization in this repository are licensed under the [MIT License](./LICENSE).

---

## Русский

### Описание
- **Интерактивная диаграмма**: сравнение LLM по качеству (Universal Index, Engineering Index, Strategy & Ops), стоимости задачи, скорости, расходу токенов и экономике подписок (`API`, `$20`, `$100`, `$200`).
- **Двуязычный интерфейс**: встроенный переключатель `RU` / `EN` и поддержка светлой/тёмной темы.
- **Автономная работа**: открывается локально без бэкенда из `index.html` или `aa-diagram.html`, а также экспортирует структурированные данные в `data/models.json`.

### Локальный запуск
1. Клонируйте репозиторий:
   ```bash
   git clone https://github.com/SpIvanM/aa-diagram.git
   cd aa-diagram
   ```
2. Откройте `index.html` (или `aa-diagram.html`) в браузере либо поднимите локальный сервер:
   ```bash
   python3 -m http.server 8080
   ```

### Архитектура автообновления
- `data/models.json` — канонический JSON-датасет моделей.
- `data/model-id-aliases.json` — таблица канонических ID и алиасов для стабильного сопоставления моделей между обновлениями.
- `versions/` — архив датированных HTML-снимков.
- `.github/workflows/pages.yml` — GitHub Actions workflow с минимальными правами для публикации `main` на GitHub Pages.
- Автоматические коммиты выполняет отдельный бот-аккаунт с правами только на этот репозиторий (см. [BOT_ONBOARDING.md](./BOT_ONBOARDING.md)).

### Атрибуция данных и лицензия
- Источник бенчмарков: [Artificial Analysis](https://artificialanalysis.ai/).
- Код и визуализация распространяются по лицензии [MIT](./LICENSE).
