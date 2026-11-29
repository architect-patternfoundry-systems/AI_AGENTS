# Python Domain Rules

Rules and patterns specific to Python development in this workspace.

## Project Structure
- `src/` - Source code
- `tests/` - Test files
- `requirements.txt` - Dependencies
- `setup.py` or `pyproject.toml` - Package configuration
- `.venv/` - Virtual environment (gitignored)

## Code Style
- Follow PEP 8 style guide
- Use black for code formatting
- Use isort for import sorting
- Use flake8 for linting
- Use mypy for type checking (if applicable)

## Dependencies
- Pin dependency versions in requirements.txt
- Use virtual environments for isolation
- Regularly update dependencies for security patches
- Document dependency decisions

## Testing
- Use pytest for testing
- Write unit tests for all functions
- Use fixtures for test data
- Maintain test coverage >80%

## Virtual Environments
- Use `python -m venv .venv` for creation
- Activate with `source .venv/bin/activate`
- Never commit .venv directory
- Document required Python version

## Environment Variables
- Use python-dotenv for environment variable management
- Never commit .env files with secrets
- Provide .env.example as template
- Use environment-specific configurations

## Asyncio & Concurrency
- **Never perform blocking/sync I/O under `asyncio.Lock`.** An `asyncio.Lock` serializes coroutines on the event loop without offloading work to a thread; synchronous database calls (`sqlite3`, sync SQLAlchemy `Session`), blocking HTTP clients, or blocking disk I/O inside an async path (especially while holding a lock) starve the event loop and trigger `LOOP_LAG`. *(Observed in `storyloom#86`.)*
- Use native async drivers (`asyncpg`, `aiosqlite`, `httpx.AsyncClient`), or offload unavoidable blocking calls via `asyncio.to_thread()` / a dedicated executor outside the event loop.

## Resource Resolution [TRIGGER: sys._MEIPASS, os.path.join, config loading, plugin discovery, asset loading, resource locator, path resolution]

Before implementing ANY of the above patterns:
1. Read ADR-015: /home/cortex/workspace/AI_AGENTS/global/adr/ADR-015-resource-resolution-priority.md
2. Use ResourceLocator base class — do NOT implement ad-hoc resolution
3. Required resources: locate_or_raise(), optional: locate()
4. Always include explicit tier conditions (never omit condition lambda)