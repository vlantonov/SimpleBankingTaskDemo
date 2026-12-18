# Simple Banking Task Demo

![Language](https://img.shields.io/badge/C%2B%2B-20-blue)
![Build](https://img.shields.io/badge/build-CMake-informational)
![License](https://img.shields.io/badge/license-MIT-green)

## Overview

A small HTTP banking service in modern C++ that demonstrates Clean Architecture and test-driven development end to end.

The service exposes a token-authenticated REST API for the core operations of a bank account — login/logout, balance, deposit, withdraw, transfer, and transaction history. It is built as a reference project: each feature is a self-contained story implemented through strict layer separation (domain → usecase → adapters → server) and backed by unit, adapter, routing, and black-box acceptance tests. It is intended for developers learning how to apply Clean Architecture, ports-and-adapters, and TDD in C++.

## Quick start

Requires CMake ≥ 3.20 and a C++20 compiler. Dependencies ([cpp-httplib](https://github.com/yhirose/cpp-httplib), [nlohmann/json](https://github.com/nlohmann/json), and [GoogleTest](https://github.com/google/googletest)) are fetched automatically by CMake.

```bash
# configure
cmake -B build -DCMAKE_BUILD_TYPE=Debug

# build everything (server + tests)
cmake --build build --parallel

# run the server (defaults to port 8080; optional port argument)
./build/backend/server/banking_server 8080
```

Convenience scripts under `infrastructure/scripts/` wrap the same commands and read the port from `infrastructure/.env`:

```bash
# generate infrastructure/.env with a BACKEND_PORT (REPO_INDEX offsets the port)
./infrastructure/scripts/setup-ports.sh

# build and start the backend in the background
./infrastructure/scripts/run-backend.sh

# stop the backend started by run-backend.sh
./infrastructure/scripts/stop-backend.sh
```

Example request flow:

```bash
# login auto-creates the user on first call and returns a session token
curl -s -X POST http://localhost:8080/api/v1/login \
  -H 'Content-Type: application/json' \
  -d '{"user":"alice","pin":"1234"}'

# use the returned token on authenticated endpoints
curl -s http://localhost:8080/api/v1/balance \
  -H 'Authorization: Bearer <token>'
```

### Tests

```bash
# build and run the unit, adapter, and routing test binaries
cmake --build build --parallel
./build/backend/usecase/usecase_tests
./build/backend/adapters/http/adapter_http_tests
./build/backend/server/server_routing_tests

# build and run the black-box acceptance tests (boots the server, hits it over HTTP)
./infrastructure/scripts/test-acceptance.sh
```

## API

All endpoints are versioned under `/api/v1`. Every endpoint except `login` requires an `Authorization: Bearer <token>` header obtained from a successful login.

| Method | Path               | Description                                                       |
|--------|--------------------|-------------------------------------------------------------------|
| POST   | `/api/v1/login`    | Authenticate a user (auto-creates on first login); returns a session token |
| POST   | `/api/v1/logout`   | Dispose the current session                                       |
| GET    | `/api/v1/balance`  | Return the authenticated user's current balance                   |
| POST   | `/api/v1/deposit`  | Add a positive `amount` to the balance; returns the updated balance |
| POST   | `/api/v1/withdraw` | Subtract a positive `amount` (≤ balance); returns the updated balance |
| POST   | `/api/v1/transfer` | Move funds to another existing user; returns both updated balances |
| GET    | `/api/v1/history`  | Return the user's transaction ledger, newest-first                |

## Architecture

The project follows Clean Architecture with dependencies pointing inward only. Each layer is a separate CMake target:

- **`backend/domain`** — framework-free request value objects (e.g. `LoginRequest`, `WithdrawRequest`) and domain exceptions. Validation lives here and throws domain exceptions. No dependency on any other layer.
- **`backend/usecase`** — one orchestrator per user-visible operation (`LoginUsecase`, `GetBalanceUsecase`, `DepositUsecase`, `WithdrawUsecase`, `TransferUsecase`, `GetHistoryUsecase`, `LogoutUsecase`). Usecases depend only on the domain and on *ports* — interfaces such as `ISessionPort`, `IAccountPort`, and `IAuthEventLogPort` — that the outer layers implement. Usecases never call one another.
- **`backend/adapters/http`** — thin controllers that translate HTTP requests into usecase calls and usecase results into JSON responses, plus a centralized `ExceptionHandler` that maps domain exceptions to HTTP status codes.
- **`backend/server`** — composition root. `server_configurator.cpp` wires concrete adapter implementations (in-memory account/session stores, a file-backed auth event log) to the usecases and registers routes on the `httplib::Server`. `main.cpp` parses the port and starts listening.
- **`acceptance/`** — black-box tests that exercise the running server over HTTP only, with a dedicated client/DTO layer and no compile-time dependency on backend internals.

Request flow: `httplib` route → HTTP controller → usecase → port implementation. Errors propagate as domain exceptions and are converted to HTTP responses by the exception handler.

What it demonstrates: ports-and-adapters dependency inversion, a rich null-free domain, thin controllers, a single composition root, and a full red-green-refactor test pyramid (usecase unit tests with fakes, adapter tests, server routing tests, and HTTP acceptance tests).

## Key decisions

- **Clean Architecture with explicit ports** — usecases depend on interfaces (`I*Port`), never on concrete adapters, so business logic stays independent of HTTP and storage. This keeps the domain testable with fakes and makes the composition root the only place that knows about concrete I/O.
- **In-memory state in the composition root, not the usecases** — account balances, sessions, and transactions are held in in-memory port implementations wired in `server_configurator.cpp`. This keeps the demo dependency-free (no database to provision) while preserving a clean seam where a real persistence adapter could be dropped in without touching domain or usecase code.
- **Centralized exception handling** — domain validation throws typed exceptions that a single `ExceptionHandler` maps to HTTP status codes (e.g. validation → 400, unauthorized → 401). Controllers stay thin and error semantics live in one place instead of being scattered across handlers.
- **Token-based sessions with auto-provisioning login** — the first login for a username creates the account transparently and issues a bearer token; subsequent requests authenticate against the active session. This keeps the API surface minimal for a demo while modeling realistic session lifecycle and logout.
- **Strict TDD and layer-per-target CMake structure** — every feature is delivered through failing-test-first cycles, and each architectural layer is its own CMake library/target so that forbidden cross-layer dependencies fail to compile rather than slipping in silently.

## License

This project is licensed under the [MIT License](LICENSE).
