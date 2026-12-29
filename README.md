# huey-dashboard
A monitoring dashboard for Huey tasks.

## Installation

```bash
pip install huey-dashboard
```

The core package does not include a database driver or an ASGI server, so it
won't add ones your app doesn't use. If your app doesn't already provide them,
install the extras you need:

| Extra        | Adds                                               | Use it when                                               |
| ------------ | -------------------------------------------------- | --------------------------------------------------------- |
| `asyncpg`    | `asyncpg`                                          | Your `db_url` starts with `postgresql+asyncpg://`         |
| `psycopg`    | `psycopg[binary]`                                  | Your `db_url` starts with `postgresql+psycopg://`         |
| `standalone` | `uvicorn[standard]`, `python-dotenv`, `websockets` | Your environment doesn't already have an ASGI server     |

For example:

```bash
pip install "huey-dashboard[standalone,asyncpg]"
```

Real-time updates use WebSockets, so your ASGI server needs WebSocket support.
Plain `uvicorn` doesn't include it; `uvicorn[standard]` does.

## Basic Usage

### 1. Initialize the Dashboard in your FastAPI app

```python
from fastapi import FastAPI
from huey_dashboard import init_huey_dashboard
from my_app.tasks import huey  # Your Huey instance

app = FastAPI()

init_huey_dashboard(
    app,
    huey,
    db_url="postgresql+asyncpg://user:pass@localhost/mydb",
    redis_url="redis://localhost:6379/0",  # Optional, for real-time updates
)
```

### 2. Initialize Worker Signals

In the module where your Huey instance is defined:

```python
from huey import RedisHuey
from huey_dashboard import init_worker_signals

huey = RedisHuey("my-app", url="redis://localhost:6379/0")

init_worker_signals(
    huey,
    db_url="postgresql+asyncpg://user:pass@localhost/mydb",
    redis_url="redis://localhost:6379/0",
)
```

---

## How to contribute

This project uses `uv` for dependency management and environment isolation.

### Prerequisites

- [uv](https://github.com/astral-sh/uv)

### Setup

```bash
uv sync
```

### Quality Checks

#### Linting & Formatting

```bash
uv run ruff check .
uv run ruff format .
```

#### Type Checking

```bash
uv run ty check
```

#### Testing

```bash
uv run pytest
```
