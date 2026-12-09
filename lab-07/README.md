# Лабораторна робота 7. Оркестрація контейнерів

[Withlist API](https://github.com/w1xes/withlist-api) · Маніфести: [`k8s/`](https://github.com/w1xes/withlist-api/tree/main/k8s) · Рішення, виміри й результати перевірок: [K8S.md](https://github.com/w1xes/withlist-api/blob/main/K8S.md) · [Pull request](https://github.com/w1xes/withlist-api/pull/6)

Wishlist з лабораторної 6 працює в локальному кластері Kubernetes: k3d (k3s у Docker) з одним server і двома agent. PostgreSQL і Redis тепер теж у кластері. Образи API й UI ті самі, що в лабораторній 6 (`ghcr.io/w1xes/withlist-*:sha-<коміт>`). UI доступний на `http://wishlist.localhost:8080`, API на `http://api.wishlist.localhost:8080`. Виконано основну частину, бонусні завдання не робив. Роботу виконано індивідуально, тому весь код і налаштування мої.

## Мій внесок

- **Кластер як код.** Конфігурація k3d з закріпленим образом k3s, namespace `wishlist`. Одна команда створює кластер і розгортає застосунок з нуля, друга видаляє все: `k8s/up.ps1` і `k8s/down.ps1`.
- **Дані.** PostgreSQL 18 як StatefulSet з PVC і headless Service, Redis як Deployment без диска. Паролі генерує `up.ps1` і створює Secret прямо в кластері, у репозиторії їх немає.
- **Застосунок.** API у двох копіях і UI як Deployment + Service, конфігурація через ConfigMap і Secret, вхід через Traefik Ingress. У API різні readiness (`/health`) і liveness (`/version`) проби. Requests і limits усіх контейнерів задано за вимірами `kubectl top` під навантаженням. Усе застосовується через `kubectl apply -k`.
- **Міграції.** Job з тим самим образом API виконує `alembic upgrade head`; API оновлюється лише після його успіху, а якщо Job упав, старі копії працюють далі.
- **Перевірка в конвеєрі.** Workflow `K8s` на кожен pull request перевіряє маніфести (`kubeconform`), створює тимчасовий кластер k3d, розгортає застосунок і перевіряє `/health` та сторінку UI через Ingress. Для `main` створено ruleset, який блокує злиття без цієї перевірки. [Успішний запуск](https://github.com/w1xes/withlist-api/actions/runs/48106547858) · [запуск із навмисно зламаною пробою](https://github.com/w1xes/withlist-api/actions/runs/48107362185).
- **Експлуатаційні перевірки.** Оновлення, відкат, видалення пода, вимкнений Redis, замалий ліміт пам'яті й зупинка вузла з Postgres, кожна з циклом запитів до API й підрахунком невдалих.

## Результати

| Показник | Значення |
|---|---|
| Від видалення кластера до робочого застосунку | 133–138 с |
| Дані Postgres після видалення пода | збереглися (читання напряму з бази) |
| Оновлення, відкат, видалення пода, без Redis, замалий ліміт пам'яті | 0 невдалих запитів |
| Зупинка вузла з Postgres на 7 хв 40 с | API недоступний близько 8 хв, після повернення вузла дані на місці |

Пояснення, чому зупинка вузла триває так довго, де фізично лежать дані і яка ціна порядку міграцій, є в `K8S.md`.

## Запуск

Потрібні Docker (близько 4 ГБ вільної пам'яті), `kubectl`, k3d 5.9.0 і вільний порт 8080. Команди для PowerShell.

```powershell
winget install --id k3d.k3d -e --version 5.9.0
git clone https://github.com/w1xes/withlist-api.git
Set-Location withlist-api
.\k8s\up.ps1
```

Після встановлення k3d відкрийте новий термінал. Скрипт створює кластер і виходить, коли застосунок готовий (близько 2,5 хвилини), а UI й API відкриваються за адресами вище. Видалення кластера разом з даними:

```powershell
.\k8s\down.ps1
```
