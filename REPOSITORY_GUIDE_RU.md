# Sales Portal - Руководство по использованию и настройке

## Обзор проекта

**Sales Portal** — это современное рабочее пространство для менеджеров по продажам, включающее отслеживание заказов, управление клиентами и продуктами, уведомления и мониторинг KPI с единой панели управления.

### Стек технологий

| Компонент | Технологии | Особенности |
|-----------|------------|-------------|
| Admin Frontend | React 19 + TypeScript + Vite + MUI + React Query | SPA, модульная структура, API слой, Socket.IO для уведомлений |
| Backend | Node.js + Express 4 + TypeScript 4.9 | REST API, Socket.IO, п Weekend архитектура, MongoDB |
| База данных | MongoDB 6 + Mongoose | Коллекции: orders, customers, products, notifications, managers |
| DevOps | Docker & Docker Compose | Запуск всего стека одной командой |

### Монорепозиторная структура

```
sales-portal/
├── backend/              # Backend API (активен)
├── admin-frontend/       # Admin SPA (активен)
├── frontend/           # НЕ АКТИВЕН (не модифицировать)
├── docs/               # Требования и документация
├── docker-compose.yml    # Оркестрация сервисов
└── README.md           # Общая документация
```

---

## 1. Требования к системе

### Обязательные требования
- **Docker Desktop 4.x+** (включая Docker Engine & Compose)
- **Node.js 22.12+** и npm (опционально, если запускаете без Docker)
- **Git** для работы с репозиторием

### Рекомендуемые инструменты
- VS Code или подобный редактор кода
- Postman для тестирования API
- Обозреватель с поддержкой Chrome DevTools

---

## 2. Быстрый запуск (Docker)

### Основные команды

```bash
# Клонирование репозитория
git clone https://github.com/<your-org>/sales-portal.git
cd sales-portal

# Первичная сборка и запуск всех сервисов
docker-compose up --build

# Последующие запуски (без пересборки)
docker-compose up

# Остановка и удаление локальных данных DB
docker-compose down -v
```

### Конфигурация через переменные окружения

Для изменения URL API для admin-frontend:

```bash
# Для локальной разработки
VITE_API_BASE_URL=http://localhost:8686/api docker-compose up --build

# Для другого окружения
VITE_API_BASE_URL=https://your-api.com/api docker-compose up --build
```

---

## 3. Точки доступа

После запуска сервисы доступны по следующим адресам:

| Сервис | URL | Назначение |
|--------|-----|-----------|
| Admin Frontend | http://localhost:8585 | Интерфейс администратора |
| Backend API | http://localhost:8686 | REST API для бизнес-операций |
| Swagger Docs | http://localhost:8686/api/docs | Документация API |
| Mongo Express | http://localhost:8081 | Интерфейс MongoDB |

### Учетные данные по умолчанию

| Роль | Username | Пароль |
|-------|----------|---------|
| Admin | `admin@example.com` | `admin123` |
| Mongo Express | `admin` | `admin` |

---

## 4. Локальная разработка (без Docker)

### Backend Development

```bash
cd backend

# Установка зависимостей
npm install

# Первичная сборка (выполняется автоматически predev)
npm run build

# Режим разработки с автоперезагрузкой
npm run dev

# Production запуск
npm run start

# Миграции настроек
npm run mongo:migrate:settings:init
npm run mongo:migrate:settings:add-core-us-cities
```

**Quality Gates (пред сдачей):**
- `npm run build` — обязателен (компиляция TypeScript)
- Нет отдельных скриптов для lint в `package.json`

### Admin Frontend Development

```bash
cd admin-frontend

# Установка зависимостей
npm install

# Режим разработки
npm run dev

# Проверка типов
npx tsc -p tsconfig.json --noEmit --pretty false

# Линтер
npm run lint

# Форматирование
npm run format

# production сборка
npm run build
```

**Quality Gates (пред сдачей):**
- `npx tsc -p tsconfig.json --noEmit --pretty false` — обязателен
- `npm run lint` — обязателен

**Требование к Node.js:**
- Версия `>=22.12.0` (см. `.nvmrc`)

---

## 5. Архитектура приложения

### Backend Architecture

**Шаги запроса:**
```
HTTP Request
    ↓
Router (endpoint + middleware chain)
    ↓
Validation Middleware (JSON schema + domain rules)
    ↓
Controller (HTTP orchestration)
    ↓
Service (business logic + DB operations)
    ↓
Model (MongoDB/Mongoose)
```

**Основные директории:**

```
backend/
├── index.ts              # Bootstrap приложения и регистрация роутеров
├── routers/              # Определения маршрутов + Swagger аннотации
├── middleware/            # Auth, schema, domain и permission checks
├── controllers/           # HTTP оркестрация и формирование ответов
├── services/              # Бизнес-логика и операции с БД
├── models/               # Mongoose schemas/models
├── data/                 # Enums, constants, JSON schemas, DTOs
├── mongo/                # DB URL + seed logic
├── utils/                # Shared helpers (JWT, date/price, validations)
└── ws/                   # Socket.IO инициализация
```

**Все API маршруты находятся под `/api`:**

#### Auth
- `POST /login`
- `POST /logout`

#### Products
- `GET /products` (пагинация)
- `GET /products/all`
- `GET /products/:productId`
- `POST /products`
- `PUT /products/:productId`
- `DELETE /products/:productId`
- `POST /products/export`

#### Customers
- `GET /customers` (пагинация + фильтры)
- `GET /customers/all`
- `GET /customers/:customerId`
- `POST /customers`
- `PUT /customers/:customerId`
- `DELETE /customers/:customerId`
- `POST /customers/export`
- `GET /customers/:customerId/orders`

#### Orders
- `GET /orders` (филитрация по status и deliveryStatus)
- `GET /orders/:orderId`
- `POST /orders`
- `PUT /orders/:orderId`
- `DELETE /orders/:orderId`
- `POST /orders/export`
- `PUT /orders/:orderId/status`
- `POST /orders/:orderId/receive`
- `POST /orders/:orderId/delivery`
- `POST /orders/:orderId/comments`
- `DELETE /orders/:orderId/comments/:commentId`
- `PUT /orders/:orderId/assign-manager/:managerId`
- `PUT /orders/:orderId/unassign-manager`

#### Users/Managers
- `GET /managers` (список менеджеров)
- `GET /managers/me`
- `GET /managers/:managerId`
- `POST /managers`
- `DELETE /managers/:managerId`
- `PATCH /managers/password/:managerId`

#### Metrics & Notifications
- `GET /metrics`
- `GET /notifications`
- `PATCH /notifications/:notificationId/read`
- `PATCH /notifications/mark-all-read`

#### Settings
- `GET /settings`
- `POST /settings` (только для init)
- `PATCH /settings` (обновление)

### Admin Frontend Architecture

**Структура приложения:**

```
admin-frontend/src/
├── main.tsx              # Bootstrap приложения
├── app/                   # App shell, providers, router
│   ├── App.tsx
│   ├── providers/         # ThemeMode, QueryClient, Snackbar, ApiEvents, Auth, Notifications
│   ├── router/            # Route tree (HashRouter) + auth guards
│   ├── layout/            # AppShell (nav, sidebar, main outlet)
│   └── config/            # Navigation configuration
├── api/                   # HTTP client, API modules, event bus
│   ├── client.ts           # Axios с интерцепторами (auth, error handling)
│   ├── events.ts           # Internal event bus
│   ├── modules/           # API contracts по доменам
│   └── types.ts           # TypeScript types
├── features/               # Domain modules
│   ├── auth/
│   ├── notifications/
│   ├── home/
│   ├── products/
│   ├── customers/
│   ├── orders/
│   ├── users/
│   └── settings/
├── components/             # Shared/common UI blocks
│   ├── shared/             # DataTable, SearchToolbar, FilterDialog, Pagination, etc.
│   └── common/             # PagePlaceholder, etc.
├── theme/                  # Theme mode + MUI theme factory
├── constants/              # Static dictionaries (manufacturers, countries, statuses)
└── utils/                  # Helper utilities
```

**Маршрутизация (HashRouter):**

Публичные маршруты:
- `/login`

Зашищенные маршруты:
- `/home`
- `/orders` и `/orders/:orderId`
- `/products` и `/products/add` и `/products/:productId/edit`
- `/customers` и `/customers/add` и `/customers/:customerId` и `/customers/:customerId/edit`
- `/managers` и `/managers/add` и `/managers/:managerId`

**Состояние данных:**
- Server state: React Query (`useQuery`, `useMutation`)
- Page UI state: Feature-level orchestration hooks
- Auth state: `AuthContext` (initializing | authenticated | unauthenticated)
- Theme mode: `ThemeModeProvider` (localStorage)

---

## 6. Работа с требованиями

### Обязательный порядок перед началом разработки

1. **Прочитать требования из `docs/`**
   - UI requirements: `docs/ui-requirements/`
   - API requirements: `docs/api-requirements/`

2. **Определить, какое приложение затронуто**
   - Backend/API/Database → `backend/AGENTS.md`
   - Admin UI → `admin-frontend/AGENTS.md`

3. **Следовать application-specific AGENTS.md** как источнику истины для:
   - Архитектуры
   - Команд
   - Конвенций
   - Quality gates

### Документация требований

```
docs/
├── ui-requirements/         # UI требования для admin-frontend
│   ├── home.md
│   ├── login.md
│   ├── navigation.md
│   ├── notifications.md
│   ├── products.md
│   ├── customers.md
│   ├── orders.md
│   └── orders-flow.md
└── api-requirements/        # API требования для backend
    ├── home.md
    ├── login.md
    ├── navigation.md
    ├── notifications.md
    ├── settings.md
    ├── customers.md
    ├── products.md
    ├── orders.md
    ├── users.md
    └── orders-flow.md
```

---

## 7. Валидация и бизнес-правила

### Backend Validation

**Двухслойная модель валидации:**
1. JSON Schema Middleware (`data/jsonSchemas/*.schema.ts`)
2. Domain Middleware (`orderMiddleware`, `productMiddleware`, `customerMiddleware`)

**Важные ограничения:**

**Заказы:**
- `products` — это массив без повторяющихся `id`
- Каждая `quantity` должна быть в диапазоне `1..settings.order.maxProductQuantityInOrder`
- Неизвестные продукты → 404
- Отсутствующий клиент → 404
- Приемка: только("//*[@status = In Process]", "deliveryStatus in [Scheduled, Partially Delivered]")
- Полная приемка → `status = Completed`, `deliveryStatus = Delivered`

**Продукты:**
- Уникальность: case-insensitive по trimmed `name`

**Клиенты:**
- Уникальность: case-insensitive по trimmed/lowercased `email`

**Настройки:**
- `delivery.defaultCities` и `delivery.pickupAddresses` должны быть синхронизированы по ключам

**Guard rails:**
- Нельзя удалить продукт, если он используется в заказе
- Нельзя удалить клиента, если он используется в заказе
- Admin нельзя удалить
- Нельзя назначить менеджера с ролью ADMIN

### Frontend Validation

**Типы форм и валидаторы находятся в `features/<module>/forms/`:**
- Touched state tracking
- Form-level validation
- Submit guards

**Конфигурация таблиц и экспорта:**
- `features/<module>/config/<module>TableColumns.ts`
- Поля сортировки, фильтры, экспортные поля

---

## 8. Lifecycle заказа

### Status axes

**Order Status:** `Draft` | `In Process` | `Completed` | `Canceled`

**Delivery Status:** `Not Scheduled` | `Scheduled` | `Partial Delivered` | `Delivered`

### State transitions

```
Initial State:
┌──────────────────┐
│ Draft           │
│ Not Scheduled   │
└──────────────────┘

Transitions:
┌─────────────┐   Schedule   ┌──────────────┐
│ Draft +      │────────────→│Draft +      │
│ Not Scheduled│─────────────│Scheduled     │
└─────────────┘             └──────────────┘
                                    │
                                    │ Process
                                    ↓
                             ┌──────────────────┐
                             │ In Process      │
                             │ Scheduled       │
                             └──────────────────┘
                                    │
                                    │ Receive (partial)
                                    ↓
                             ┌──────────────────┐
                             │ In Process      │
                             │ Partial Delivered│
                             └──────────────────┘
                                    │
                                    │ Receive (full)
                                    ↓
                             ┌──────────────────┐
                             │ Completed       │
                             │ Delivered       │
                             └──────────────────┘

From Any State:
┌─────────────┐   Cancel   ┌──────────────┐
│ *+           │────────────→│ Canceled      │
│ Not Scheduled│─────────────│               │
│ Scheduled     │             └──────────────┘
└─────────────┘

From Canceled Only:
┌─────────────┐   Reopen   ┌──────────────┐
│ Canceled     │────────────→│ Draft         │
│              │─────────────│ Not Scheduled │
└─────────────┘             └──────────────┘
```

### Business Rules

- Only Draft orders can be updated (`PUT /orders/:orderId`)
- Delivery can be created/edited only while order is `Draft`
- Transition to `In Process` requires delivery present and `Scheduled`
- Cancel is allowed only when delivery status is `Not Scheduled` or `Scheduled`, and no products received
- Reopen is allowed only from `Canceled`

---

## 9. Authentication & Authorization

### REST Auth

**Flow:**
1. Login creates/reuses token, returns in `Authorization` header
2. Token stored in `Token` collection (server-side session-like)
3. All requests require `Authorization: Bearer <token>` header
4. Invalid/expired tokens return 401
5. Active token TTL extended by 24h on each authorized request

**Logout:**
- Removes current token from `Token` collection

### Frontend Auth

**Keys in localStorage:**
- `admin-frontend-access-token`
- `admin-frontend-user`
- `admin-frontend-theme-mode`

**Auth states:** `initializing` | `authenticated` | `unauthenticated`

**Auth flow:**
1. App boots → check localStorage for token
2. If token → verify with `/managers/me`
3. If valid → state = `authenticated`
4. If invalid or missing → redirect to `/login`

---

## 10. Real-time Notifications

### Notification Flow

```
Backend:
  - NotificationService.create()
    ↓
  - Persist in Notification collection (with expiresAt)
    ↓
  - Emit socket event `new_notification` to user room
    ↓
  - Scheduled cleanup (daily at 00:00) removes expired notifications

Frontend:
  - Socket.IO client connects on app boot
  - Subscribes to user room
  - Receives real-time notifications
  - Updates notifications bell + toast
```

### Socket Auth

```
Handshake:
  - token from socket.handshake.auth.token
  - Validates same as REST JWT
```

---

## 11. Code Conventions

### Backend Conventions

**TypeScript:**
- Target: `es2016`
- Module: `commonjs`
- Output: `dist/`

**Function signatures:**
- If function needs >3 arguments, pass single typed object instead

**API Response Shape:**
```typescript
// success
{
  IsSuccess: true,
  <DomainKey>: <Data>,
  ErrorMessage?: string
}

// error
{
  IsSuccess: false,
  ErrorMessage: string
}

// Exceptions:
// DELETE endpoints → 204 No Content
// Export endpoints → file with Content-Disposition
```

**Swagger:**
- All routes documented with JSDoc
- UI: `/api/docs`
- Sources: `dist/routers/*.router.js` (requires build first)

### Frontend Conventions

**data-testid Attributes**
```
Pattern: <scope>-<entity>-<element>
Examples:
  - login-page-username-field
  - orders-create-submit-button
  - products-list-table-header
  - order-details-delivery-tab

Rules:
  - Use only data-testid
  - Values must be static and business-meaningful
  - No random suffixes, UUIDs, timestamps
  - Index-based suffixes allowed (-row-0, -item-1)
```

**Text Management:**
- Domain text in `<feature>.ui-text.ts`
- Shared text in `components/shared/shared.ui-text.ts`

**Formatting (Prettier):**
- No semicolons
- Single quotes
- Trailing commas: all
- Print width: 100

**State Management:**
- Server state: React Query hooks
- Page UI state: Feature-level orchestration hooks
- No direct backend calls in pages (use hooks)

---

## 12. Environment Variables

### Backend (.env recommended)

```bash
PORT=8686
SECRET_KEY=your-secret-key-here
ENVIRONMENT=local
MONGO_URI_LOCAL=mongodb://mongo:27017/aqa-course
DB_USERNAME=your-atlas-username
DB_PASSWORD=your-atlas-password
SWAGGER_SERVER_URL=http://localhost:8686
```

### Admin Frontend (.env)

```bash
# Development
VITE_API_BASE_URL=http://localhost:8686/api

# Production
VITE_API_BASE_URL=https://your-api.com/api
```

---

## 13. Quality Gates

### Backend Pre-handoff Checklist

- [ ] Build passes: `npm run build`
- [ ] New/changed endpoints wired in router + exported in `routers/index.ts`
- [ ] JSON schema, DTO, middleware, and Swagger aligned
- [ ] Response envelope consistent (`IsSuccess`, `ErrorMessage`, domain key)
- [ ] Business invariants preserved (status transitions, delete guards)
- [ ] Migrations added for production data changes
- [ ] No unrelated refactors outside task scope

### Admin Frontend Pre-handoff Checklist

- [ ] Code in correct layer (`api`, `features`, `components/shared`, `app`)
- [ ] `data-testid` coverage for interactive elements
- [ ] Existing IDs not broken
- [ ] Typecheck passes: `npx tsc -p tsconfig.json --noEmit --pretty false`
- [ ] Lint passes: `npm run lint`
- [ ] For large changes: `npm run build`

---

## 14. Debugging & Troubleshooting

### Common Issues

**Frontend cannot connect to Backend:**
```bash
# Check if services are running
docker-compose ps

# Check backend logs
docker-compose logs backend

# Check frontend environment
# admin-frontend should have VITE_API_BASE_URL set correctly
```

**MongoDB connection issues:**
```bash
# Check mongo container
docker-compose logs mongo

# Restart stack
docker-compose down -v
docker-compose up --build
```

**TypeScript errors in Frontend:**
```bash
# Run typecheck
npx tsc -p tsconfig.json --noEmit --pretty false

# Check tsconfig.app.json for correct path mappings
```

**Build failures in Backend:**
```bash
# Clean build
cd backend
rimraf dist

# Rebuild
npm run build

# Check tsconfig.json
```

### Port Conflicts

If ports are already in use:

```yaml
# docker-compose.yml
services:
  mongo:
    ports:
      - "27017:27017"  # Change if needed
  mongo-express:
    ports:
      - "8081:8081"   # Change if needed
  backend:
    ports:
      - "8686:8686"    # Change if needed
  admin-frontend:
    ports:
      - "8585:8585"    # Change if needed
```

---

## 15. Deployment & Cutover

### Admin Frontend Cutover

See `admin-frontend/CUTOVER.md` for details:
- Preflight checks
- Rollout steps
- Smoke checklist
- Rollback procedure

**Build stages:**
1. Node build stage (`npm ci`, `npm run build`)
2. Nginx stage serving `dist/` on port 8585
3. SPA fallback configured in `nginx.conf`

### Backend Deployment

**Production checklist:**
- Update `ENVIRONMENT` variable
- Set proper `MONGO_URI` (Atlas or production)
- Update `SECRET_KEY`
- Set `SWAGGER_SERVER_URL` if needed
- Run migrations if schema changes
- Ensure `npm run build` works

---

## 16. Workflow для разработки

### Для Backend задач

1. Проверить `docs/api-requirements/` для требований
2. Обновить JSON schema в `data/jsonSchemas/`
3. Обновить DTO в `data/types/dto/`
4. Реализовать middleware проверки
5. Добавить method в controller с конвертным ответом
6. Реализовать service логику + side effects
7. Зарегистрировать route в router + добавить Swagger block
8. Экспортировать через `routers/index.ts`
9. Запустить `npm run build`
10. Проверить через Swagger docs

### Для Admin Frontend задач

1. Проверить `docs/ui-requirements/` для требований
2. Добавить API contract в `api/modules/<entity>.api.ts`
3. Добавить React Query hooks в `features/<entity>/hooks/`
4. Добавить конфигурацию таблицы/фильтров в `features/<entity>/config/`
5. Создать компоненты в `features/<entity>/components/`
6. Собрать страницы в `features/<entity>/pages/`
7. Централизовать текст в `<entity>.ui-text.ts`
8. Добавить маршруты в `AppRouter.tsx` и `navigation.ts`
9. Добавить `data-testid` для всех интерактивных элементов
10. Запустить `npx tsc` и `npm run lint`

---

## 17. Forbidden Rules (ВАЖНО)

### НИКОГДА не модифицировать:

- ❌ **`frontend/`** директория — НЕ активна
- ❌ **`admin-frontend-access-token`**, `admin-frontend-user`, `admin-frontend-theme-mode` — localStorage keys (без миграции)
- ❌ **Существующие `data-testid` значения** — без явной миграции
- ❌ **Response envelope** — без явной миграции
- ❌ **Backend API contract** — без изменения frontend consumer

### Всегда:

- ✅ Проверять `docs/` перед реализацией
- ✅ Следовать application-specific `AGENTS.md`
- ✅ Добавлять `data-testid` для новых элементов
- ✅ Сохранять обратную совместимость API
- ✅ Запускать quality gates перед сдачей

---

## 18. Helpful Resources

### Internal Documentation

- `AGENTS.md` — Общее руководство для AI агентов
- `backend/AGENTS.md` — Backend архитектура и конвенции
- `admin-frontend/AGENTS.md` — Frontend архитектура и конвенции
- `docs/` — UI и API требования
- `admin-frontend/README.md` — Frontend обзор и требования
- `admin-frontend/CUTOVER.md` — Выкат на production

### External Dependencies

- [React Documentation](https://react.dev/)
- [MUI Documentation](https://mui.com/material-ui/)
- [React Query Documentation](https://tanstack.com/query/latest/)
- [Express Documentation](https://expressjs.com/)
- [Mongoose Documentation](https://mongoosejs.com/docs/)
- [Socket.IO Documentation](https://socket.io/docs/v4/)
- [Swagger Documentation](https://swagger.io/docs/)

---

## 19. Быстрый FAQ

**Q: Как сбросить локальные данные?**
```bash
docker-compose down -v
# Удаляет все volumes в том числе mongo-data
```

**Q: Как посмотреть логи?**
```bash
# Все сервисы
docker-compose logs

# Конкретный сервис
docker-compose logs backend
docker-compose logs admin-frontend
```

**Q: Как重新构建 frontend?**
```bash
cd admin-frontend
rm -rf dist node_modules
npm install
npm run build
```

**Q: Как задать свою базу данных?**
```bash
# Отредактируйте backend/.env
ENVIRONMENT=production
MONGO_URI_LOCAL=mongodb://your-host:27017/db-name
```

**Q: Как изменить порт?**
```yaml
# docker-compose.yml
services:
  backend:
    ports:
      - "YOUR_PORT:8686"
```

---

## 20. Резюме

Sales Portal — это полнофункциональное бизнес-приложение с четко определенной архитектурой, конвенциями и workflow.

### Ключевые принципы:

1. **Requirements-first** — всегда начинать с чтения документации
2. **Quality gates** — баги и изменения не сдаются без проверок
3. **Feature-first** — работа структурно, повторное использование компонентов
4. **Contract stability** — backward compatibility для API
5. **Testable** — data-testid для UI automation, Swagger для API

### Standard workflow для новой фичи:

```
1. Читать требования (docs/)
   ↓
2. Изучить архитектуру (AGENTS.md)
   ↓
3. Планировать реализацию (сначала backend, потом frontend)
   ↓
4. Реализовать с соблюдением конвенций
   ↓
5. Запускать quality gates
   ↓
6. Проверять через UI/Swagger
   ↓
7. Commit с clear message
```

---

*Generated: 2026-04-26*
*Repository: sales-portal*
*Version: Latest*
