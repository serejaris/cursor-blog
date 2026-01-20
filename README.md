# ai-blog-cursor

Личный блог в формате **статичных HTML‑страниц** (без сборки) с деплоем на **Vercel**.

## Где лежат статьи

- Папка: `posts/`
- Формат URL: `/posts/YYYY-MM-DD-slug/`
- Файл: `posts/YYYY-MM-DD-slug/index.html`

## Первый пост

- Статья: `posts/2026-01-20-kursor-kak-rabotat/index.html`
- Черновик (исходник текста): `posts/2026-01-20-kursor-kak-rabotat.md`

## Локальный просмотр

Из корня репозитория:

```bash
python3 -m http.server 4173
```

Затем открывай:

- `/` — `index.html` (оглавление)
- `/about/` — “Об авторе”
- `/posts/2026-01-20-kursor-kak-rabotat/` — статья

## Деплой на Vercel (без сборки)

- В проекте есть `vercel.json` с настройками **Other / no build**.
- В Vercel при импорте выбери preset **Other** и убедись, что build command пустой.

## SEO (важное)

- Автор контента везде указан как **Сережа Рис** (мета `author` + JSON‑LD).
- Для индексации добавлены `robots.txt` и `sitemap.xml`.
  - В `sitemap.xml` нужно заменить `https://YOUR_PROJECT.vercel.app` на реальный домен после первого деплоя.

## Как добавить новый пост

1. Создай папку: `posts/YYYY-MM-DD-slug/`
2. Добавь страницу: `posts/YYYY-MM-DD-slug/index.html`
3. Добавь ссылку на пост в `index.html`
4. Добавь URL в `sitemap.xml`

