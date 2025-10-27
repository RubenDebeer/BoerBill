# BoerBill - Billing System

A billing system built with Go following Hexagonal Architecture principles.

## Architecture

This project follows the Hexagonal Architecture (Ports and Adapters) pattern:

```
┌─────────────────────────────────────────────────────┐
│                   Infrastructure                     │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │   HTTP API  │  │   Database   │  │  External   │ │
│  │  (Adapter)  │  │  (Adapter)   │  │   APIs      │ │
│  └─────────────┘  └──────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────┘
           │                 │                 │
           ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────┐
│                Application Layer                     │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │   HTTP Port │  │Storage Port  │  │Service Port │ │
│  │(Interface)  │  │ (Interface)  │  │(Interface)  │ │
│  └─────────────┘  └──────────────┘  └─────────────┘ │
│                                                     │
│  ┌─────────────────────────────────────────────────┐ │
│  │            Application Services                 │ │
│  │         (Use Cases / Business Logic)            │ │
│  └─────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────┐
│                  Domain Layer                       │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │  Entities   │  │    Value     │  │  Domain     │ │
│  │             │  │   Objects    │  │  Services   │ │
│  └─────────────┘  └──────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────┘
```

## Project Structure

```
├── cmd/                    # Application entry points
│   └── api/               # HTTP API server
├── internal/              # Private application code
│   ├── domain/           # Domain layer (entities, value objects, domain services)
│   ├── application/      # Application layer (use cases, services)
│   ├── ports/           # Ports (interfaces)
│   └── adapters/        # Adapters (implementations)
│       ├── http/        # HTTP adapters
│       ├── storage/     # Database adapters
│       └── external/    # External service adapters
├── pkg/                  # Public library code
├── configs/             # Configuration files
├── migrations/          # Database migrations
├── scripts/            # Build and deployment scripts
└── tests/              # Integration and e2e tests
```

## Getting Started

1. Install dependencies:
```bash
go mod tidy
```

2. Run the application:
```bash
go run cmd/api/main.go
```

## Core Principles

- **Independence**: The core business logic doesn't depend on external frameworks
- **Testability**: Each layer can be tested in isolation
- **Flexibility**: Easy to swap out adapters without affecting business logic
- **Single Responsibility**: Each component has a clear, single purpose