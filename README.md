# Документация разработчика FORMAT

Этот файл является основным текстовым артефактом для отчета по документации
разработчика. Рядом лежат два HTML-артефакта:

- `doxygen.html` - HTML-документация по ключевым backend-классам и
  интерфейсам, собранная из Doxygen/JSDoc-комментариев.
- `swagger.html` - HTML-страница Swagger/OpenAPI для testing backend.

## Нужно ли делать Doxygen для frontend

Для текущего отчета Doxygen по frontend делать не нужно. Doxygen полезнее всего
для backend-ядра, где есть классы, сервисы, интерфейсы, DTO и публичный API. Во
frontend проект построен на Next.js App Router и Feature-Sliced Design, поэтому
его удобнее документировать через структуру слоев, назначение директорий и
поток данных. Это описано ниже.

Если комиссия отдельно потребует автодокументацию по frontend, в Doxygen можно
добавить `frontend/src/**/*.ts` и `frontend/src/**/*.tsx`, но практическая
ценность будет ниже, чем у backend-документации и Swagger.

## Назначение системы

FORMAT - веб-сервис для проведения настраиваемых оценочных методик. Пользователь
создает проект, выбирает шаблон методики, создает экземпляр оценки, отвечает на
вопросы и получает рассчитанные результаты и аналитические показатели.

Новая версия `format_new` разделяет ответственность так:

- frontend отвечает за пользовательский интерфейс, маршруты и BFF-прокси;
- backend владеет доменными правилами, расчетами, доступом, сессиями и БД;
- PostgreSQL хранит пользователей, проекты, экземпляры оценок, runs и snapshots;
- OpenTelemetry/метрики/логи используются для наблюдаемости.

## Архитектура

```mermaid
flowchart LR
  browser["Браузер"]
  frontend["Frontend: Next.js App Router"]
  bff["BFF route handlers: /api/*"]
  backend["Backend: NestJS API"]
  db["PostgreSQL + Prisma"]
  templates["Шаблоны методик на TypeScript"]
  telemetry["OpenTelemetry, логи, метрики"]

  browser --> frontend
  frontend --> bff
  bff --> backend
  backend --> db
  backend --> templates
  backend --> telemetry
  frontend --> telemetry
```

Поток запроса:

1. Браузер обращается только к frontend origin.
2. Frontend вызывает свои route handlers `/api/*`.
3. BFF проксирует запрос во внутренний NestJS backend.
4. Backend проверяет сессию, права доступа и DTO.
5. Доменные сервисы выполняют операцию и обращаются к Prisma.
6. Prisma сохраняет данные в PostgreSQL.
7. Метрики, трассы и JSON-логи уходят в observability pipeline.

Backend не должен быть напрямую открыт браузеру в production. Публичная точка
входа - frontend/reverse proxy, а backend остается внутренним сервисом.

## Структура репозитория

| Путь                 | Назначение                                                           |
| -------------------- | -------------------------------------------------------------------- |
| `backend/`           | NestJS API, доменная логика, авторизация, Prisma, шаблоны и расчеты. |
| `frontend/`          | Next.js App Router приложение, BFF route handlers, FSD-структура.    |
| `docs/`              | Архитектура, ADR, окружения, runbooks и документация разработчика.   |
| `docker-compose.yml` | Локальная PostgreSQL-инфраструктура для разработки.                  |
| `AGENTS.md`          | Правила архитектуры и разработки для автоматизированных агентов.     |

## Backend

Backend разделен на доменные NestJS-модули. Контроллеры описывают HTTP API и
Swagger-декораторы, сервисы содержат доменные правила, проверки доступа и вызовы
Prisma.

| Модуль    | Ключевые файлы                                     | Ответственность                                                                |
| --------- | -------------------------------------------------- | ------------------------------------------------------------------------------ |
| App       | `backend/src/app.module.ts`, `backend/src/main.ts` | Композиция модулей, middleware, validation, Swagger.                           |
| Auth      | `backend/src/auth/*`                               | Регистрация, вход, opaque sessions, email/phone verification, TOTP, audit log. |
| Users     | `backend/src/users/*`                              | Профиль пользователя и связанные DTO.                                          |
| Projects  | `backend/src/projects/*`                           | Проекты, ownership checks, архивирование, проектная аналитика.                 |
| Templates | `backend/src/templates/*`                          | Реестр методик, template engine, workflow, расчеты и аналитика.                |
| Instances | `backend/src/instances/*`                          | Экземпляры оценки: проект + версия шаблона + настройки.                        |
| Runs      | `backend/src/runs/*`                               | Черновики, ответы, завершение run, immutable snapshots результатов.            |
| Feedback  | `backend/src/feedback/*`                           | Обратная связь и вложения.                                                     |
| Health    | `backend/src/health/*`                             | `/health`, `/ready`, `/metrics` для проверок и мониторинга.                    |
| OpenAPI   | `backend/src/openapi/*`                            | Генерация OpenAPI-документа для Swagger.                                       |

Ключевые элементы backend, которые покрыты комментариями и попадают в
`doxygen.html`:

| Элемент                 | Файл                                             | Назначение                                               |
| ----------------------- | ------------------------------------------------ | -------------------------------------------------------- |
| `bootstrap`             | `backend/src/main.ts`                            | Запуск NestJS, middleware, validation pipe и Swagger UI. |
| `AppModule`             | `backend/src/app.module.ts`                      | Корневая композиция NestJS-модулей.                      |
| `createOpenApiDocument` | `backend/src/openapi/create-openapi-document.ts` | Создание OpenAPI-документа из Swagger-декораторов.       |
| `PrismaService`         | `backend/src/common/prisma.service.ts`           | Единый Prisma Client provider.                           |
| `AuthService`           | `backend/src/auth/auth.service.ts`               | Auth/session/security workflow.                          |
| `ProjectsService`       | `backend/src/projects/projects.service.ts`       | Проекты, доступ и аналитика.                             |
| `InstancesService`      | `backend/src/instances/instances.service.ts`     | Жизненный цикл экземпляров оценки.                       |
| `RunsService`           | `backend/src/runs/runs.service.ts`               | Жизненный цикл run и workflow evaluation.                |
| `TemplatesRegistry`     | `backend/src/templates/templates.registry.ts`    | Реестр версий методик.                                   |
| `TemplateEngine`        | `backend/src/templates/template-engine.ts`       | Валидация, workflow, расчеты и analytics.                |
| `TemplateDefinition`    | `backend/src/templates/types.ts`                 | Неизменяемый контракт методики.                          |
| `TemplateEvaluation`    | `backend/src/templates/types.ts`                 | Результат вычисления run.                                |
| `HealthController`      | `backend/src/health/health.controller.ts`        | Health/readiness/metrics endpoints.                      |

## Шаблоны методик

Методики описываются TypeScript-кодом в `backend/src/templates/*.template.ts`.
Одна версия шаблона содержит:

- `settings` - настройки экземпляра оценки;
- `questions` - вопросы для пользователя;
- `functions` - чистые функции расчета;
- `analytics` - показатели для отображения;
- `presentation` - секции и порядок отображения;
- `projectAnalytics` - агрегаты по проекту.

Версия шаблона иммутабельна. Если меняется расчетное поведение, создается новая
версия `(templateId, version)`. Завершенные runs хранят snapshots ответов и
результатов.

## Frontend

Frontend построен на Next.js App Router и Feature-Sliced Design.

| Слой     | Путь                    | Ответственность                                        |
| -------- | ----------------------- | ------------------------------------------------------ |
| App      | `frontend/src/app`      | Маршруты, layouts, route handlers, композиция страниц. |
| Widgets  | `frontend/src/widgets`  | Крупные UI-блоки страниц.                              |
| Features | `frontend/src/features` | Пользовательские сценарии и действия.                  |
| Entities | `frontend/src/entities` | UI-представление доменных сущностей.                   |
| Shared   | `frontend/src/shared`   | API client, UI primitives, config, utilities.          |

Браузер не вызывает backend напрямую. Для API используется same-origin `/api/*`,
а route handlers проксируют запросы во внутренний backend с сохранением cookie и
request id.

## Swagger/OpenAPI

Testing Swagger был получен через SSH-туннель к `concept-app`:

```bash
ssh -i ~/.ssh/yandex-key -N -L 44001:127.0.0.1:5001 amkazanov@37.230.169.5
```

После открытия туннеля Swagger доступен локально по:

```text
http://127.0.0.1:44001/docs
```

Итоговый HTML-артефакт лежит в:

```text
docs/developer/swagger.html
```

## Локальный запуск

Минимальный запуск для разработки:

```bash
npm install
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local
docker compose up -d postgres
npm run prisma:generate -w backend
npm run prisma:migrate -w backend
npm run dev
```

Важно: локальный PostgreSQL из `docker-compose.yml` публикуется на
`localhost:55432`, поэтому `DATABASE_URL` должен указывать на этот порт.

Проверочные URL:

| URL                            | Ожидаемый результат                    |
| ------------------------------ | -------------------------------------- |
| `http://localhost:3000`        | Frontend открывается.                  |
| `http://localhost:4000/health` | `{"status":"ok"}`                      |
| `http://localhost:4000/ready`  | `{"status":"ready"}` при доступной БД. |
| `http://localhost:4000/docs`   | Swagger UI.                            |

## Финальные файлы для отчета

Для отчета нужны только эти три файла:

1. `docs/developer/README.md`
2. `docs/developer/doxygen.html`
3. `docs/developer/swagger.html`
