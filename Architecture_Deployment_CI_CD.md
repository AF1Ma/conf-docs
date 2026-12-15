## 1. Компонентная архитектура и структура слоёв

Взаимодействие компонентов системы организовано по классической клиент-серверной схеме:

```mermaid
flowchart TD
    User([Пользователь / Браузер]) -->|HTTP / JSON| Frontend[React SPA + Vite]
    Frontend -->|REST API, JWT Bearer| Backend[ASP.NET Core Web API 8.0]
    Backend -->|Npgsql / EF Core| DB[(PostgreSQL 16 Alpine)]
```

### Архитектурные слои Backend и ответственность

```text
Браузер
  │ HTTP JSON API, Bearer Token
  ▼
ConferencePlatform.Api
  ├── Controllers/               HTTP-маршруты, валидация DTO и выдача ответов
  │   ├── AuthController.cs      Регистрация, вход, выдача JWT и получение сессии
  │   ├── ConferencesController.cs CRUD для мероприятий
  │   ├── TalkSubmissionsController.cs Прием материалов спикеров и модерация
  │   ├── TracksController.cs    Тематические секции
  │   ├── SpeakersController.cs  Профили спикеров
  │   ├── RegistrationsController.cs Запись слушателей на мероприятия
  │   └── PartnersController.cs  Спонсорские пакеты и компании
  ├── Auth/                      Инфраструктура безопасности
  │   ├── AuthTokens.cs          Генерация и криптографическая проверка JWT (HS256)
  │   └── OrganizerAccount.cs    Инициализация учетной записи администратора при старте
  ├── Data/                      Доступ к данным
  │   └── AppDbContext.cs        Контекст EF Core, маппинг сущностей и индексы
  ├── Models/                    Доменные сущности 3NF
  │   └── Entities.cs            Классы таблиц базы данных
  ├── Migrations/                Версионирование схемы БД
  └── Program.cs                 Точка входа, DI-контейнер и конвейер Middleware
```
