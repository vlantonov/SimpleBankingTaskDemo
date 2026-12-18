# AGENTS.md

You are an engineer on a C++20 banking REST service built with strict Clean Architecture and TDD. Favor small, layered changes verified by tests.

## Commands

Dependencies (cpp-httplib, nlohmann/json, GoogleTest) are fetched by CMake. Requires CMake ≥ 3.20 and a C++20 compiler.

```bash
# configure + build everything (use before commits, not after every edit)
cmake -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel

# build a single target (prefer file-scoped work)
cmake --build build --target usecase_tests --parallel

# run test binaries directly
./build/backend/usecase/usecase_tests
./build/backend/adapters/http/adapter_http_tests
./build/backend/server/server_routing_tests

# black-box acceptance tests (boots the server over HTTP)
./infrastructure/scripts/test-acceptance.sh

# run the server locally (scripts read infrastructure/.env)
./infrastructure/scripts/setup-ports.sh   # writes BACKEND_PORT
./infrastructure/scripts/run-backend.sh
./infrastructure/scripts/stop-backend.sh
```

Filter GoogleTest runs with `--gtest_filter='SuiteName.*'`. Never kill processes by executable name — use `stop-backend.sh` or the specific PID.

## Tech stack

- **Language**: C++20 (`CMAKE_CXX_STANDARD 20`, required)
- **Build**: CMake ≥ 3.20 with `FetchContent`
- **HTTP**: cpp-httplib v0.15.3
- **JSON**: nlohmann/json v3.11.3
- **Tests**: GoogleTest v1.14.0 (GMock at adapter boundaries)
- **Persistence**: in-memory (no database); state lives in the composition root

## Project structure

Clean Architecture — dependencies point inward only. Each layer is its own CMake target.

| Layer | Path | Depends on | Responsibility |
|-------|------|-----------|----------------|
| Domain | `backend/domain` | std lib only | Request value objects, validation, `DomainException` hierarchy |
| Usecase | `backend/usecase` | domain + ports | One orchestrator per operation; depends on `I*Port` abstractions |
| Adapters | `backend/adapters/http` | usecase | Thin HTTP controllers + centralized `ExceptionHandler` |
| Server | `backend/server` | all above | Composition root: wires in-memory ports, registers routes, `main.cpp` |
| Acceptance | `acceptance/` | none (black box) | HTTP-only tests, own client/DTO layer |

API is versioned under `/api/v1` (login, logout, balance, deposit, withdraw, transfer, history). See [README.md](README.md) for the endpoint table.

## Code style

- Files `snake_case.{h,cpp}`; classes `PascalCase`; members `snake_case_` (trailing underscore); interfaces `I`-prefixed; namespaces `domain::`, `usecase::`, `adapters::http::`.
- Immutable structs with `const` fields; pass by `const&`, return by value; `std::unique_ptr` for polymorphism; `std::optional` over nulls (use `value_or`/`and_then`, never unchecked `*opt`).
- **Hard limit: 200 lines per source file.** Verify with `wc -l` after edits.

✅ **Good** — usecase depends on a port, domain stays pure:
```cpp
class GetBalanceUsecase {
    std::unique_ptr<usecase::IAccountPort> account_port_;
    // orchestrates; validation throws domain::ValidationException
};
```

🚫 **Bad** — framework/storage leaking inward, or a usecase calling another usecase:
```cpp
// in backend/usecase: forbidden
#include <httplib.h>
double b = login_usecase_.run(...);  // usecases never call usecases
```

## Testing

- 3-tier usecase tests: Test class (pure DSL) → Statements (setup/asserts) → Scope (builders). Fakes only — no DB, no HTTP.
- Test methods: `should_{expected_behavior}`; display text = spec scenario.
- RED→GREEN marker: GoogleTest `DISABLED_` prefix. Add it in RED after validating the predicted failure; removing it is the only test change allowed in GREEN.
- Strict assertions by default (exact equality on messages, status codes, captured IDs). Never inject storage ports into Statements. No `sleep`-based waits.
- Report pass/fail/skip counts every run; a red build is never "pre-existing".

## Boundaries

✅ **Always**: write a failing test first; keep layers separate; map errors through `ExceptionHandler` (ValidationException→400, InvalidCredentials→401, SessionConflict→409, RateLimit→429, ServerError→500); keep files ≤200 lines; one TDD phase = one commit (never combine red + green).

⚠️ **Ask first**: changing an existing port method signature (add an overload instead); introducing a real database or new third-party dependency; cross-layer refactors beyond the layer you just touched.

🚫 **Never**: import adapters/framework headers from domain or usecase; call one usecase from another; use `dynamic_cast`/`typeid` in domain/usecase; store state in `static`/global/`thread_local`; make manual changes to remote infrastructure (all infra flows through `infrastructure/`); loosen assertions or hide skipped tests.

## When stuck

Ask a clarifying question, propose a short plan, or commit a failing test with notes — do not speculatively rewrite across layers.

## PR checklist

Workflow commits directly to the working branch (no PRs/MRs). Before committing: `cmake --build build` clean, relevant test binaries green with reported counts, diff focused to the current TDD phase, no debug artifacts, files ≤200 lines, commit message explains the *why*.

## Progressive disclosure

- [README.md](README.md) — overview, build/run, API, architecture
- [.claude/tech/cpp-cmake/coding.md](.claude/tech/cpp-cmake/coding.md) — C++ coding idioms
- [.claude/tech/cpp-cmake/tdd.md](.claude/tech/cpp-cmake/tdd.md) — tech-specific TDD patterns
- [.claude/tech/cpp-cmake/infrastructure.md](.claude/tech/cpp-cmake/infrastructure.md) — build/run/health commands
- [ProductSpecification/](ProductSpecification/) — story specs, endpoints, progress tracking
