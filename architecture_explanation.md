# FastAPI Repository Architecture Overview

## 1. Main Purpose of the Project

**FastAPI** is a modern, high-performance Python web framework for building APIs. It's built on top of two key technologies:

- **Starlette** — ASGI framework for building fast web services
- **Pydantic** — Data validation using Python type hints

The framework enables developers to build production-ready APIs with minimal code by leveraging Python type hints for:
- Request validation and serialization
- Automatic OpenAPI schema generation
- Interactive documentation (Swagger UI & ReDoc)
- Type safety throughout the request lifecycle

**Key design goals**: Fast, easy to learn, fewer bugs, intuitive editor support, minimal code duplication, and standards-based (OpenAPI/JSON Schema compatible).

## 2. Main Folders and Their Roles

### Core `fastapi/` Directory

| Folder/File | Purpose |
|---|---|
| `fastapi/applications.py` | **The main entry point** — `FastAPI` class that extends Starlette's `Starlette`. Holds the router, configuration, and orchestrates the request lifecycle. |
| `fastapi/routing.py` | **Route matching and dispatch** — `APIRouter`, `APIRoute`, path operation registration, URL pattern matching, and route prioritization. |
| `fastapi/dependencies/` | **Dependency injection** — `Depends`, `get_dependant`, `solve_dependencies`. Resolves function dependencies (database sessions, auth, etc.) for each request. |
| `fastapi/exception_handlers.py` | **Error handling** — `http_exception_handler`, `request_validation_exception_handler`, `websocket_request_validation_exception_handler`. Converts exceptions to HTTP responses. |
| `fastapi/responses.py` | **Response types** — `JSONResponse`, `HTMLResponse`, `ORJSONResponse`, `StreamingResponse`, `FileResponse`. Different ways to return data to clients. |
| `fastapi/requests.py` | **Request handling** — `Request` wrapper, body parsing, file upload support. |
| `fastapi/middleware/` | **Middleware stack** — CORS, GZIP, HTTPS redirect, trusted host, WSGI integration. ASGI middleware that runs per-request. |
| `fastapi/openapi/` | **OpenAPI schema generation** — `get_openapi`, docs HTML generation (`get_swagger_ui_html`, `get_redoc_html`). Generates the API specification automatically. |
| `fastapi/utils.py` | **Utility functions** — `generate_unique_id`, `is_body_allowed_for_status_code`, `jsonable_encoder`. |
| `fastapi/_body_limit.py` / `fastapi/_form_limits.py` | **Body parsing limits** — Middleware and utilities for restricting request body size and form field counts. |
| `fastapi/_compat.py` | **Compatibility layer** — Python version compatibility shims. |

### Supporting Structure

- `docs_src/` — Tutorial and example projects
- `tests/` — Test suite
- `scripts/` — Helper scripts
- `pyproject.toml` — Project configuration, dependencies (Starlette, Pydantic, anyio, etc.)

## 3. Where the Application Starts

### Program Entry Point

- `fastapi/__main__.py` — When running `python -m fastapi`, this calls `cli.main()` which prints an error message if `fastapi[standard]` isn't installed, then runs the CLI.

### FastAPI App Creation

The typical start happens when a developer creates a `FastAPI` instance in their own code:

```python
from fastapi import FastAPI

app = FastAPI()
```

This `app` object is an ASGI application that can be served by any ASGI server (Uvicorn, Hypercorn, etc.).

### ASGI Server Integration

The app is typically run with:

```bash
uvicorn my_app:app
# or
fastapi dev my_app.py
```

## 4. How Main Modules Are Connected

### The Object Model

```
FastAPI (applications.py)
    ↑ extends Starlette
    |
    |-- router (APIRouter instance)
    |-- dependencies list
    |-- middleware stack
    |-- exception handlers
    |-- openapi configuration
```

### Registration Flow

1. **Path operation decorators** (`@app.get()`, `@app.post()`, etc.) register routes on the internal `APIRouter`

2. **`APIRouter.include_router()`** merges sub-routers into the main router (supports prefix, tags, dependencies)

3. **Dependencies** are registered globally or per-route via `Depends()` and solved together with the path operation

4. **Middleware** wraps the ASGI app in the order declared

5. **Exception handlers** are registered to catch specific exception types

### Key Connectors

- **`dependencies/utils.py`** — `solve_dependencies()` resolves all `Depends()` calls and injects values
- **`routing.py`** — `APIRouter.matches()` matches incoming scopes to routes
- **`openapi/utils.py`** — `get_openapi()` generates the OpenAPI schema from all registered routes
- **`exception_handlers.py`** — Handlers are looked up by exception type during request processing

## 5. Execution Flow of a Typical Request

Here's what happens when a request hits a FastAPI application:

### 1. ASGI Receive

The ASGI server (Uvicorn) receives the request and creates the ASGI scope/event stream.

### 2. Middleware Pipeline

Middleware runs in registered order:
- Body limit middleware (if configured)
- CORS middleware
- Custom middleware
- Exception middleware

Each middleware gets `scope, receive, send` and can modify the scope or response.

### 3. Route Matching

`APIRouter._match(scope)` iterates through effective candidates to find a matching route:

- Matches URL path + method
- Handles mounted routers/sub-apps
- Returns `Match.FULL`, `Match.PARTIAL`, or `Match.NONE`

### 4. Dependency Resolution

If a route matches:

- `solve_dependencies()` resolves all `Depends()` calls
- Dependencies can read from scope, query params, path params, body, cookies, headers
- Results are packaged into a `dependant` object

### 5. Endpoint Execution

The path operation function runs with injected dependencies:

```python
async def read_item(item_id: int = Path(), db: Session = Depends(get_db)):
    # ... business logic
    return {"item_id": item_id, "db": db}
```

### 6. Response Serialization & Validation

- Return value is serialized (usually to JSON)
- If `response_model` is set, Pydantic validates and serializes the output
- Non-compliant data raises a 500 error

### 7. Exception Handling

If any step above raises an exception:

- FastAPI checks for registered exception handlers
- HTTP exceptions (4xx) are returned directly
- Validation errors become 422 responses
- Unhandled exceptions become 500 responses (in debug mode) or generic 500

### 8. Response Sent

The final ASGI response is sent back through the middleware stack (reverse order) to the client.

## 6. Files a New Developer Should Understand First

### Priority Order (lowest to highest learning curve):

1. **`fastapi/applications.py`** — Start here. Understand the `FastAPI` class, its `__init__` parameters, and how `include_router()` works. This is the main entry point.

2. **`fastapi/routing.py`** — Essential for understanding how routes are registered (`@app.get()`, `@router.get()`), how `APIRouter` works, and how URL matching happens.

3. **`fastapi/dependencies/`** — Critical for real applications. Read `models.py` (the `Dependant` class) and `utils.py` (`solve_dependencies`). This is how FastAPI injects databases, auth, etc.

4. **`fastapi/responses.py`** — Learn the different response types. Most beginners start with `JSONResponse` or just returning dicts.

5. **`fastapi/exception_handlers.py`** — Understand how errors are converted to HTTP responses. Important for building robust APIs.

### Quick Start Pattern

Every FastAPI app follows this skeleton:

```python
from fastapi import FastAPI

app = FastAPI()

# Add middleware, include routers, etc.

@app.get("/items/{item_id}")
async def read_item(item_id: int):
    return {"item_id": item_id}
```

Then run with: `uvicorn my_module:app --reload`
