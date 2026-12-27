# solar-fleet-monitor

A platform for processing and monitoring telemetry from inverters, batteries and electricity meters across a fleet of solar energy sites.

## Status

Currently in early development.

## Prerequisites

- Git
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- Python 3.13 (managed through uv)

## Getting Started

### Environment Setup

Clone the repository:

```bash
git clone https://github.com/elisew-code/solar-fleet-monitor.git
cd solar-fleet-monitor
```

Install project and development dependencies using the lockfile:

```bash
uv sync --locked
```

Install pre-commit hooks:

```bash
uv run pre-commit install
```

## Development Commands

| Task | Command |
| --- | --- |
| Lint code | `uv run ruff check .` |
| Automatically fix lint violations | `uv run ruff check --fix .` |
| Check formatting | `uv run ruff format --check .` |
| Apply formatting | `uv run ruff format .` |
| Static type checking | `uv run mypy src tests` |
| Run tests | `uv run pytest` |
| Generate coverage report | `uv run pytest --cov=solar_fleet_monitor --cov-report=term-missing` |
| Run all pre-commit checks | `uv run pre-commit run --all-files` |