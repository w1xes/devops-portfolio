# Лабораторна робота 6. Розгортання на PaaS

[Withlist API](https://github.com/w1xes/withlist-api) · [Withlist UI](https://github.com/w1xes/withlist-ui) · Рішення, налаштування й виміри: [DEPLOY.md](https://github.com/w1xes/withlist-api/blob/main/DEPLOY.md)

Wishlist розгорнуто на Render у двох середовищах, staging і production, з керованими Postgres і Redis. Роботу виконано індивідуально на форках `withlist-api` і `withlist-ui`, а не на моїх `wishlist-*` з лабораторних 4 і 5. Образи публікуються в GHCR з тегом `sha-<коміт>`: `ghcr.io/w1xes/withlist-api` і `ghcr.io/w1xes/withlist-ui`.

| Середовище | API | UI | Postgres | Redis |
|---|---|---|---|---|
| staging | <https://withlist-api-staging.onrender.com> | <https://withlist-ui-staging.onrender.com> | Neon | Aiven for Valkey |
| production | <https://withlist-api-prod.onrender.com> | <https://withlist-ui-prod.onrender.com> | Neon | Upstash |

Redis staging винесено в Aiven, а не в Upstash, бо безкоштовний план Upstash дає лише одну базу. Безкоштовні сервіси Render засинають без трафіку, тому перший запит після паузи повільний.

## Мій внесок

Роботу виконано індивідуально, тому весь код і налаштування мої.

- **Застосунок для PaaS.** У API виправив міграції: перша ревізія була порожньою, бо таблиці створював сам застосунок, тепер `alembic upgrade head` будує схему з нуля й бере адресу бази з тих самих змінних `DB_*`, що й API. Додав `/version`, `/health` (503 лише без бази), пул з'єднань з обмеженнями, коректне завершення за `SIGTERM`, TLS до бази й Redis; збій Redis не ламає запити, відповідь береться з бази. [PR API №1](https://github.com/w1xes/withlist-api/pull/1) · [PR UI №1](https://github.com/w1xes/withlist-ui/pull/1)
- **Один образ UI.** Адреса API не вшивається під час збирання: nginx підставляє `API_BASE` і `PORT` під час старту й віддає їх браузеру як `/config.js`. Той самий образ проходить staging і йде в production. Будь-який маршрут застосунку повертає `index.html`.
- **Конвеєр.** Push у `main` збирає образ, виконує міграцію (лише API) і викликає deploy hook Render для staging, чекає `/version` потрібного sha, запускає smoke test. Для production потрібне підтвердження в environment `production`, далі та сама послідовність з тим самим sha. Окремий workflow відкату викочує попередній sha без міграцій.
- **Налаштування середовищ.** Створив чотири сервіси Render, окремі проєкти Neon для staging і production з роллю бази лише для даних (міграції виконує власник схеми), налаштував environments, secrets і variables у GitHub. [PR API №3](https://github.com/w1xes/withlist-api/pull/3)
- **Скорочення до умови.** Прибрав усе, чого умова не вимагала. [PR API №2](https://github.com/w1xes/withlist-api/pull/2) · [PR UI №2](https://github.com/w1xes/withlist-ui/pull/2)
- **Докази.** Release через staging і production з підтвердженням, другий release, відкат production на попередній sha. [PR API №4](https://github.com/w1xes/withlist-api/pull/4) · [PR API №5](https://github.com/w1xes/withlist-api/pull/5) · [PR UI №3](https://github.com/w1xes/withlist-ui/pull/3)

## Запуски в GitHub Actions

| Подія | API | UI |
|---|---|---|
| Перший release: staging, потім production після підтвердження | [запуск](https://github.com/w1xes/withlist-api/actions/runs/47855852524) | [запуск](https://github.com/w1xes/withlist-ui/actions/runs/47855843628) |
| Другий release API | [запуск](https://github.com/w1xes/withlist-api/actions/runs/47903507318) | |
| Відкат production на попередній sha (міграція пропущена, дані на місці) | [запуск](https://github.com/w1xes/withlist-api/actions/runs/48095697921) | |

Свідомо прийняті недоліки й відхилення від умови записані в `DEPLOY.md`: міграція й deploy не атомарні, тому кожна міграція має бути сумісною з попередньою версією коду; підтвердження production виконую сам, бо працюю без напарника.

## Що не зроблено

Відновлення production-бази з копії та відмова Redis на staging (локально перевірена в Compose, на staging ні). З бонусів не зроблено expand/contract. Поточний стан кожного пункту видно в розділах «Експлуатація» й «Бонуси» файлу `DEPLOY.md`.
