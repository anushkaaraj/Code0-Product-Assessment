# Section 3: setup() and __call__ — The App Comes Alive

## 1. setup() (line 1148) — Automatic Documentation Routes

**What it does:**  
When the app object is created, `setup()` registers several automatic routes:
- `/openapi.json` → serves the OpenAPI schema (the JSON describing your API)
- `/docs` → serves Swagger UI (interactive documentation in the browser)
- `/redoc` → serves ReDoc (another interactive documentation page)
- `/docs/oauth2-redirect` → handles OAuth2 authorization redirect in Swagger UI

**Why it's needed:**  
Without these, you wouldn't get automatic API documentation just by writing routes. The schema is built from the routes you've registered, and Swagger/ReDoc let you try the API from a browser.

**How it connects to other files:**  
- Uses `self.add_route(...)` (Starlette's routing helper) to add routes
- Uses `self.openapi()` (line 1113) to get the schema — that method lives in this file too and calls `get_openapi()` from `fastapi/openapi/utils.py`
- Uses `get_swagger_ui_html()` and `get_redoc_html()` from `fastapi/openapi/docs.py` (imported at line 23-27)

**Real-world example:**  
```python
from fastapi import FastAPI

app = FastAPI(title="My API")   # setup() runs automatically after __init__

# After this, visiting:
#   /openapi.json → JSON schema of all routes
#   /docs → Swagger UI
#   /redoc → ReDoc page
```

**Python concept — inner functions:**  
Look at how `setup()` creates a route with a local function:

```python
async def openapi(req: Request) -> JSONResponse:
    schema = self.openapi()
    return JSONResponse(schema)

self.add_route(self.openapi_url, openapi, include_in_schema=False)
```

The function `openapi` is defined inside `setup()` and captures `self` from the enclosing scope (this is called a **closure**). When a request arrives at `/openapi.json`, FastAPI calls this function with the request.

### Execution flow of setup()

```
FastAPI(...) → __init__ runs → (router, state, webhooks created) 
         │
         ▼
setup() called (automatically, when openapi_url is set)
         │
         ▼
Creates routes:
  /openapi.json  → openapi(req) function
  /docs         → swagger_ui_html(req) function
  /redoc        → redoc_html(req) function
         │
         ▼
App now serves docs at /docs, /redoc, /openapi.json
```

---

## 2. __call__ (line 1203) — How Requests Reach Your Endpoints

This is the **most important method** in the whole file. Every web server calls this function when a request comes in.

**What it does:**  
`__call__` receives the raw ASGI request (`scope, receive, send`) and passes it to the Starlette machinery. It also handles the "lifespan" scope (startup/shutdown of the server).

**Why it's needed:**  
This is the entry point of the ASGI protocol. All requests and websocket connections go through it.

**How it connects to other files:**  
- Calls `super().__call__(scope, receive, send)` → Starlette's request processing
- Sets `scope["root_path"]` if there's a root path
- Handles lifespan events (line 1206-1216): it calls `lifespan()` from `fastapi/telemetry/_runtime.py`
- Has logic for native telemetry (lines 1217-1229) — wraps the app with telemetry

**Simple real-world example:**  
```python
# This is the "front door" of your API:
# When you curl http://localhost:8000/items/1
# → ASGI server calls app(scope, receive, send)
# → __call__ runs → Starlette finds the matching route in app.router
```

**Python concepts used:**  
- `async def` — this method is a coroutine that the server awaits  
- `scope, receive, send` — the three arguments of the ASGI protocol  
- `__call__` — special method; when you write `app = FastAPI()`, Python automatically makes the instance callable: `app(...)` calls `__call__`  

### Execution flow of a request

```
[Client sends request]
        │
        ▼
[ASGI server] calls: app(scope, receive, send)
        │
        ▼
FastAPI.__call__ (line 1203)
        │
        ▼
setup() already added routes:
   /openapi.json, /docs, /redoc  (these are just routes too)
   your routes: @app.get("/items/{id}")  (added via decorators)
        │
        ▼
Starlette's router (via super().__call__) matches the URL
        │
        ▼
Found matching path operation (e.g., get /items/5)
        │
        ▼
Dependency resolution happens (fastapi.dependencies.utils.solve_dependencies)
        │
        ▼
Path operation function is called with dependencies injected
        │
        ▼
Response is serialized and sent back
        │
        ▼
[Client receives response]
```

---

**Checkpoint:** Does this explain what setup() does and how __call__ makes requests flow? If yes, reply "yes" and I'll explain **Section 4**: the route decorator methods like `get()`, `post()`, and how they register routes into the router. If something is unclear, tell me which part.