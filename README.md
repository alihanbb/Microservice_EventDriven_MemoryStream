# Modular Monolith E-Commerce

A .NET 9 e-commerce platform that is deployed as a single ASP.NET Core process and internally split into isolated modules. Modules never reference each other. They exchange facts through a process-local event bus, with Outbox and Inbox persistence guaranteeing at-least-once delivery and idempotent consumption.

## Highlights

- **Modular monolith** — Payment, Loyalty, and Notification live in the same host with independent `DbContext` instances and PostgreSQL schemas.
- **In-memory event bus** — `System.Threading.Channels` with bounded backpressure and parallel handler execution.
- **Outbox / Inbox** — publisher and consumer dual-write problems are solved without an external broker.
- **Observability** — OpenTelemetry traces exported to Jaeger, including inbox dispatch spans linked via W3C `traceparent`.

## Architecture

The host (`src/ModularMonolith`) is the composition root. It registers modules, the event bus, telemetry, health checks, and Swagger. Each module owns its domain, application, infrastructure, and HTTP surface.

```
src/
├── ModularMonolith/                 Host API and composition root
├── Modules/
│   ├── Payment/                     Checkout; publishes PaymentSucceededEvent
│   ├── Loyalty/                     Points; inbox-consumes payments; publishes PointsAddedEvent
│   └── Notification/                Transactional email via MailKit
└── Shared/
    ├── SharedBus/                   Event contracts, Outbox/Inbox entities
    ├── SharedInfrastructure/        Event bus, processors, telemetry
    └── SharedKernel/                Shared result and HTTP helpers
```

Isolation rules:

1. No project references between modules.
2. Communication only through events in `SharedBus`.
3. One `DbContext` and schema per module that persists data.
4. Namespaces stay inside the owning module.

### Database

One PostgreSQL database (`modular_monolith_db`) is shared. Schema isolation keeps tables private:

| Module | Schema | Tables |
|--------|--------|--------|
| Payment | `payment` | `Payments`, Outbox |
| Loyalty | `loyalty` | `UserPoints`, Outbox, Inbox |

### Module map

| Module | Responsibility | Listens | Publishes | Persistence |
|--------|----------------|---------|-----------|-------------|
| Payment | Checkout (`POST /api/payment/process`), MediatR + FluentValidation | — | `PaymentSucceededEvent` | `payment` |
| Loyalty | 1 point per 10 TL; inbox processing | `PaymentSucceededEvent` | `PointsAddedEvent` | `loyalty` |
| Notification | SMTP email (MailKit) | `PaymentSucceededEvent`, `PointsAddedEvent` | `EmailSentEvent` | none |

## Messaging

### In-memory event bus

`InMemoryEventBus` writes to a bounded `Channel<IEvent>`. `PublishAsync` is non-blocking. `EventBusBackgroundService` reads the channel, opens a DI scope per event, and runs all `IEventHandler<T>` implementations with `Task.WhenAll`. Handler failures are isolated and logged.

The `IEventBus` abstraction is the swap point for RabbitMQ or Kafka later; application code stays unchanged.

### Outbox (publisher)

1. The domain change and an `OutboxMessage` are saved in the same database transaction.
2. `OutboxProcessorService` polls pending rows and publishes them to the bus.
3. Delivery is at-least-once.

### Inbox (consumer)

1. `InboxSaverWrapper` persists the raw event as an `InboxMessage` in the consuming module’s schema.
2. `InboxProcessorService` (one per module `DbContext`) polls batches of 20 every 5 seconds and dispatches to the real handler.
3. `InboxMessage.Id` (`= Event.Id`) has a unique constraint; duplicates are skipped.
4. Failed handlers retry up to three times (`MaxRetries`). Exhausted messages become dead letters and are logged at critical level.
5. Each dispatch opens a child span `inbox.dispatch {EventType}` using the stored W3C trace context.

Registration example (Loyalty):

```csharp
services.AddInboxEventHandler<PaymentSucceededEvent, PaymentSucceededEventHandler, LoyaltyDbContext>();
services.AddInbox<LoyaltyDbContext>();
```

### Event flow

```
Client  POST /api/payment/process
          │
          ▼
  Payment module
    1. Persist Payment
    2. Persist OutboxMessage          same transaction
          │
          ▼
  OutboxProcessorService              poll ~5s
    3. Publish to InMemoryEventBus
          │
          ▼
  EventBusBackgroundService
    4. Dispatch subscribers in parallel
          │
     ┌────┴──────────────────────┐
     ▼                           ▼
  InboxSaverWrapper          Notification handler
  (Loyalty)                  send payment email
    5. Write InboxMessage
          │
          ▼
  InboxProcessorService               poll ~5s
    6. Handle PaymentSucceededEvent
    7. Persist UserPoints + Outbox (PointsAddedEvent)
    8. Mark inbox processed
          │
          ▼
  PointsAddedEvent → Notification
```

| Event | Publisher | Consumers |
|-------|-----------|-----------|
| `PaymentSucceededEvent` | Payment | Loyalty, Notification |
| `PointsAddedEvent` | Loyalty | Notification |
| `EmailSentEvent` | Notification | audit / log |

## Stack

| Area | Choice |
|------|--------|
| Runtime | .NET 9, ASP.NET Core Minimal APIs |
| Data | PostgreSQL 16, EF Core 9, Npgsql |
| Patterns | Modular monolith, CQRS, Outbox, Inbox |
| Libraries | MediatR, FluentValidation, MailKit |
| Telemetry | OpenTelemetry → Jaeger |
| Packaging | Docker, Docker Compose |

## Getting started

### Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [Docker Desktop](https://www.docker.com/products/docker-desktop)

### Infrastructure

Compose expects environment variables for ports and credentials (`APP_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_PORT`, `PGADMIN_EMAIL`, `PGADMIN_PASSWORD`, `PGADMIN_PORT`, `JAEGER_UI_PORT`, `JAEGER_OTLP_GRPC_PORT`, `JAEGER_OTLP_HTTP_PORT`). Provide them in a `.env` file next to `docker-compose.yml`, then:

```bash
docker-compose up -d
```

Typical local mappings (must match `appsettings.json`):

| Service | Default |
|---------|---------|
| PostgreSQL | `localhost:5492` |
| pgAdmin | `http://localhost:8090` |
| Jaeger UI | `http://localhost:16686` |
| OTLP gRPC | `localhost:4317` |

### Application

```bash
cd src/ModularMonolith
dotnet run
```

EF Core migrations run on startup.

| Surface | URL |
|---------|-----|
| Swagger UI | `http://localhost:5000` (route prefix is empty) |
| HTTPS | `https://localhost:5001` |
| Live health | `/healthz/live` |
| Ready health | `/healthz/ready` |

### API

- `POST /api/payment/process` — process a payment
- `GET /api/loyalty/points/{userId}` — read loyalty points

### Email

SMTP is configured under the `Email` section in `src/ModularMonolith/appsettings.json` (`Host`, `Port`, `FromEmail`, `Password`, `EnableSsl`).

### Docker image (CI)

Pushes to `master` build and publish the image defined in `src/ModularMonolith/Dockerfile` via `.github/workflows/main.yml`.
