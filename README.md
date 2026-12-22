# Почему упал трафик: SEO-скилл для Claude и Codex

Разбирает просадку трафика из Яндекса и Google: когда началась, какие страницы и запросы упали, что в это время меняли на сайте.

```sh
npx skills add costeels/seo-traffic-drop-skill
```

Данные берутся из [PR-CY](https://pr-cy.ru/pages/mcp/): Вебмастер, Search Console, Вордстат, живая выдача и аудит сайта по одному ключу. Работает в Claude Code, Codex, Cursor, OpenCode и других агентах со скиллами.

## Что спросить

- Почему на example.com упал трафик из Яндекса?
- Просели позиции, разбери
- Это сезонность или мы что-то сломали?

## Что получите

- Дата перелома: обрыв за день или плавное снижение.
- Страницы и запросы, на которых потеряны клики.
- Тип падения: позиции, спрос, сниппет, выпавшие страницы.
- Причины с проверкой: какой факт подтверждает каждую и какой мог бы её опровергнуть.

## Как подключить

1. Поставьте скилл командой выше.
2. Подключите MCP-сервер PR-CY, как описано ниже.
3. Напишите агенту задачу обычными словами.

Скопируйте API-ключ в [настройках PR-CY](https://a.pr-cy.ru/settings/api/) и сохраните его в переменной окружения:

```sh
export PR_CY_API_KEY="ваш_ключ"
```

Codex:

```sh
codex mcp add pr-cy --url https://mcp-server.pr-cy.ru/mcp/ --bearer-token-env-var PR_CY_API_KEY
```

Claude Code:

```sh
claude mcp add --transport http pr-cy https://mcp-server.pr-cy.ru/mcp/ --header "Authorization: Bearer $PR_CY_API_KEY"
```

Настройки для других агентов и условия доступа по тарифам — на [странице MCP-сервера](https://pr-cy.ru/pages/mcp/).

## Что нужно

Сайт должен быть добавлен в PR-CY как проект, с подключённым Вебмастером или Search Console.

Проверки выдачи, Вордстата и страниц расходуют лимиты аккаунта PR-CY. Скиллы только читают данные и ничего не меняют в проекте.

## Другие скиллы

- [claude-seo-yandex](https://github.com/costeels/claude-seo-yandex): аудит под Яндекс, точки роста, изменения на сайте
- [yandex-wordstat-skill](https://github.com/costeels/yandex-wordstat-skill): частотность, сезонность и группы запросов
- [yandex-vs-google-skill](https://github.com/costeels/yandex-vs-google-skill): где сайт есть в одном поисковике и нет в другом
- [seo-impact-skill](https://github.com/costeels/seo-impact-skill): помогла ли правка title, H1 или текста
- [seo-content-brief-skill](https://github.com/costeels/seo-content-brief-skill): ТЗ на статью по живой выдаче
- [seo-weekly-report](https://github.com/costeels/seo-weekly-report): SEO-отчёт за неделю в Telegram

Сделали свой скилл на этом сервере? Пришлите ссылку в Issues. Список инструментов есть в [документации](https://github.com/costeels/pr-cy-mcp-docs).

## Лицензия

MIT. Проект сделала команда PR-CY. С Anthropic, OpenAI, Яндексом и Google он не связан.
