# Websites

Примеры сайтов и веб-страниц.

## Проекты

### web-studio-landing

Лендинг студии веб-разработки «Сайты для малого бизнеса» — статический сайт
(HTML + CSS + JS), без сборки и зависимостей.

- `index.html` — разметка страницы
- `styles.css` — стили
- `script.js` — интерактив (меню, форма)

## Публикация

Сайт развёрнут на VPS `103.102.229.165` (Ubuntu 24.04, nginx):

| Адрес | Что |
|---|---|
| `http://103.102.229.165/` | этот лендинг |
| `http://103.102.229.165/app/` | веб-приложение «Текст по-человечески» (text_in_other_words) |
| `http://103.102.229.165/api/health` | health-check бэкенда приложения |

Репозиторий клонирован на сервер в `/home/agent/projects/websites`,
nginx отдаёт файлы из `/home/agent/projects/websites/web-studio-landing`
(конфиг: `/etc/nginx/sites-available/text-in-other-words`).

### Обновление сайта на сервере

```bash
ssh root@103.102.229.165 "cd /home/agent/projects/websites && git pull"
```

Перезагрузка nginx не нужна — статические файлы отдаются сразу.