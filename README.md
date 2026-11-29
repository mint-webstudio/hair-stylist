# Kristina — мини-сайт

Статический одностраничный сайт: `index.html` + папка `images/` (фото в WebP).
Сборка и зависимости не нужны.

## Структура
- `index.html` — вся разметка и стили
- `images/` — фото (WebP). Чтобы заменить фото, положи файл с тем же именем или поменяй `src` в `<img>`.
- `vercel.json` — конфиг Vercel (cleanUrls, заголовки безопасности)

## Локальный просмотр
Открыть `index.html` в браузере или `npx serve .`

## Деплой на Vercel
1. Add New → Project, импортировать репозиторий.
2. Framework Preset: Other. Build Command и Output Directory пустые.
3. Deploy. Каждый push в `main` деплоится автоматически.

## Публикация на GitHub
```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin git@github.com:<user>/<repo>.git
git push -u origin main
```
