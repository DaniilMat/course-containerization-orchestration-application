# Assistant

Персональный ассистент на FastAPI. Репозиторий ведётся в рамках лабораторных по Docker и Kubernetes.

Автор: Матвеев Д.А., ИСУ 466659

## Как запустить

```bash
docker build -t matveev-assistant:v1 .
docker build -t matveev-assistant:final -f Dockerfile.optimized .
docker run -d --name matveev-assistant -p 5489:5489 \
  -e APP_OWNER=matveev \
  -e APP_SECRET=<ваш_секретный_ключ> \
  matveev-assistant:final
```
	
## Переменные окружения

| Переменная | Для чего | Пример |
| --- | --- | --- |
| `APP_OWNER` | ваша фамилия, показывается на главной | `matveev` |
| `APP_SECRET` | секретный ключ для эндпоинта `/secret/...` | задаётся при запуске |
| `PORT` | порт приложения | `5489` |

## Как проверить

```bash
curl http://localhost:5489/health
docker ps --filter "name=matveev-assistant"   # статус (healthy)
```

## Хранение данных

Создаются: volume `matveev-pgdata` (данные PostgreSQL) и сеть `matveev-backend`.

```bash
docker volume create matveev-pgdata
docker network create matveev-backend

docker run -d --name matveev-postgres --network matveev-backend \
  -e POSTGRES_USER=<пользователь> -e POSTGRES_PASSWORD=<пароль> -e POSTGRES_DB=<база> \
  -v matveev-pgdata:/var/lib/postgresql/data postgres:15

docker run -d --name matveev-assistant --network matveev-backend -p 8059:8059 \
  -e PORT=8059 -e APP_OWNER=matveev -e APP_SECRET=<ключ> \
  -e DATABASE_URL="postgresql://<пользователь>:<пароль>@matveev-postgres:5432/<база>" \
  -v "$(pwd)/config":/app/config:ro matveev-assistant:v3
```

## Docker Compose

Стек из трёх сервисов: приложение `app` (FastAPI), PostgreSQL `db` и Redis `redis` (кэш погоды). Переменные берутся из `.env` (образец: `.env.example`).

```bash
cp .env.example .env   # заполните своими значениями
docker compose up -d --build
```

Порты: приложение `APP_PORT`, PostgreSQL `PG_PORT`, Redis `REDIS_PORT`. Данные БД хранятся в volume `matveev-pgdata`, сервисы связаны сетью `matveev-backend`.

Масштабирование приложения (хостовые порты назначаются случайно):

```bash
docker compose down
docker compose -f docker-compose.scale.yml up -d --build --scale app=3
docker compose -f docker-compose.scale.yml ps
```

## Kubernetes

Манифесты лежат в `k8s/`. Нужны `minikube` и `kubectl`.

```bash
minikube start --driver=docker
docker build -t matveev-assistant:v5 .
minikube image load matveev-assistant:v5

cp k8s/app-secret.example.yaml k8s/app-secret.yaml   # впишите свои значения
kubectl apply -f k8s/app-configmap.yaml -f k8s/app-secret.yaml
kubectl apply -f k8s/postgres-pvc.yaml -f k8s/postgres-deployment.yaml -f k8s/postgres-service.yaml
kubectl apply -f k8s/redis-deployment.yaml -f k8s/redis-service.yaml
kubectl apply -f k8s/app-deployment.yaml -f k8s/app-service.yaml
```

Проверка:

```bash
kubectl get all
minikube service matveev-assistant --url
curl <url>/health
```
