# Запуск MATSUO ADD PLANNER — инструкция

Проект рассчитан на Cloudflare Free + Telegram Bot API. Это не отдельное Android-приложение: участники открывают Mini App из Telegram.

## 1. Что потребуется один раз

1. Аккаунт Cloudflare.
2. Доступ к Telegram-боту `@MatsuoAddPlannerBot` через BotFather и его токен.
3. Числовой Telegram ID владельца и постоянного администратора. Их можно узнать, написав боту `/id` после публикации webhook либо через надёжного Telegram ID-бота.
4. Репозиторий GitHub для исходников (если выбрана публикация через GitHub).

## 2. Создать ресурсы Cloudflare

1. В Cloudflare откройте **Workers & Pages → Create → Worker**.
2. Для публикации из исходников удобнее использовать Wrangler/GitHub deployment. В проекте уже есть `wrangler.toml`.
3. Конфигурация содержит D1 и R2 bindings. Актуальный Wrangler умеет автоматически создавать поддерживаемые ресурсы при deploy, но проверьте, что Worker действительно получил bindings `DB` и `MEDIA`.
4. Если ресурсы создаются вручную, создайте D1 database с именем `matsuo-add-planner` и R2 bucket `matsuo-add-planner-media`, затем внесите выданный `database_id` в `wrangler.toml`.

## 3. Применить структуру D1

После создания D1 выполните из папки проекта:

```bash
npx wrangler d1 migrations apply matsuo-add-planner --remote
```

Это создаст таблицы пользователей, заявок, состояния планировщика, журнала и отправленных напоминаний.

## 4. Добавить секреты Worker

В Cloudflare Dashboard откройте Worker → **Settings → Variables and Secrets** и добавьте секреты:

- `BOT_TOKEN`
- `OWNER_TELEGRAM_ID`
- `ADMIN_TELEGRAM_IDS`
- `APP_URL`
- `WEBHOOK_SECRET`
- `MEDIA_SIGNING_SECRET`

`OWNER_TELEGRAM_ID` и `ADMIN_TELEGRAM_IDS` — именно числовые Telegram ID, не `@username`.

Для `ADMIN_TELEGRAM_IDS` укажите ID пользователя `@bwqliji`. Владелец — ID `@chxdemv`. Не присылайте токен бота или секреты в этот чат.

Сгенерируйте `WEBHOOK_SECRET` и `MEDIA_SIGNING_SECRET` как две разные длинные случайные строки. Не используйте один секрет для обоих назначений.

## 5. Опубликовать и настроить бота

1. Разверните Worker вместе с каталогом `public`.
2. Скопируйте публичный URL Worker и установите его в `APP_URL`.
3. Установите Telegram webhook на адрес `https://ВАШ-WORKER.workers.dev/telegram/webhook`, передав тот же `WEBHOOK_SECRET` в параметре `secret_token`.
4. В BotFather привяжите домен через `/setdomain` к домену Worker и проверьте настройки Mini App. Скрипт webhook дополнительно задаёт кнопку Mini App в меню бота.
5. Откройте бота, отправьте `/start`, нажмите кнопку открытия Mini App.
6. Откройте Mini App от имени владельца. Сервер сверит Telegram ID и создаст запись владельца с полными правами.
7. Повторите `/start` и проверку от имени постоянного администратора. Он получит права на расписание, публикации и медиа, но не на управление доступом.

Скрипт `scripts/setup-webhook.mjs` с переменными `BOT_TOKEN`, `APP_URL`, `WEBHOOK_SECRET` автоматически устанавливает webhook, команды бота и кнопку Mini App в меню Telegram.

Бот поддерживает `/start`, `/open`, `/today`, `/week`, `/mytasks`, `/id` и `/help`; также отправляет уведомления о назначении задач и напоминания за 15 минут до размещения.

## 6. Проверка после публикации

- Откройте `https://ВАШ-WORKER.workers.dev/health` — должен вернуться JSON с `ok: true`.
- Откройте Mini App только из Telegram, а не обычной вкладкой браузера.
- Убедитесь, что владелец отображается как владелец, администратор — как администратор.
- Создайте тестовое размещение, загрузите небольшую фотографию, проверьте её на втором аккаунте.
- Назначьте задачу пользователю, который уже открыл бота через `/start`; проверьте уведомление и напоминание.
- Подайте тестовую заявку с третьего аккаунта и проверьте одобрение владельцем.

## Правило форматов и ротации

- Matsuo Agency — сторис-баннер.
- Matsuo Chat — сторис-видео.
- Matsuo Dispatch и Matsuo KF — одинаковый формат в рамках одной недели: неделя 1 — свободное фото, неделя 2 — рекламный баннер; затем цикл повторяется.
- Начало недели 1 настраивается владельцем/администратором в профиле Mini App.

## Бесплатные лимиты

Бесплатность означает работу в пределах квот Cloudflare Free, а не безлимитное хранение и трафик. На дату сборки документации ориентиры такие: Workers Free — до 100 000 запросов в сутки; D1 Free — до 5 млн прочитанных строк в день, 100 000 записанных строк в день и до 500 MB на базу; R2 Free — 10 GB-month Standard storage, 1 млн Class A и 10 млн Class B операций в месяц. Если превысить квоты, некоторые запросы могут временно перестать работать до сброса дневного лимита или потребовать сокращения данных. Следите за Usage в Cloudflare Dashboard.

Официальные страницы лимитов и тарифов:
- https://developers.cloudflare.com/workers/platform/limits/
- https://developers.cloudflare.com/d1/platform/pricing/
- https://developers.cloudflare.com/d1/platform/limits/
- https://developers.cloudflare.com/r2/pricing/

## Безопасность

- Никогда не публикуйте `BOT_TOKEN`, `WEBHOOK_SECRET`, `MEDIA_SIGNING_SECRET` и API-токен Cloudflare.
- Не делайте D1 или R2 публичными.
- Владелец и администраторы задаются числовыми Telegram ID.
- Перед реальной работой проверьте вход владельца и второго пользователя на реальных Telegram-аккаунтах.
