# Mise en Place

[![Coverage Status](https://coveralls.io/repos/github/acostajs/mise-en-place/badge.svg?branch=main)](https://coveralls.io/github/acostajs/mise-en-place?branch=main)

A **Flask REST API** for restaurant staff scheduling: manage employees and plan their shifts. It comes with a terminal client built with **Textual** to manage the data from the command line.

This is the first version of **Mise en Place**, which is being rebuilt as a scheduling **SaaS** for restaurants, with a **FastAPI** backend and a **React + Next.js** frontend.

The API is covered by unit, integration, smoke and Locust load tests, with **99% test coverage** and checks running in CI.

🌐 Project page: [acostajs.github.io/pages/mise-en-place.html](https://acostajs.github.io/pages/mise-en-place.html)

---

# Features

* REST endpoints to create, read, update and delete employees and shifts
* Request validation and serialization with Marshmallow
* SQLite database through Flask-SQLAlchemy
* Terminal client (Textual) with employees, shifts and logs tabs

---

# Roadmap: Mise en Place SaaS

* Move the backend to **FastAPI** with PostgreSQL
* Build the web app in **React, TypeScript and Next.js**
* Accounts for restaurants and their teams, weekly schedule planning and shift swaps
* Deploy a live demo

---

# Tech Stack

### Backend

* Flask
* Flask-SQLAlchemy
* SQLite
* Marshmallow

### Testing

* pytest
* Requests
* Locust
* pytest-cov

### Code Quality

* Ruff
* Lefthook
* GitHub Actions

### Development

* Astral uv

---

# Project Structure

```text
backend/
    models/
    app.py
    database.py
    schemas.py

tui/
    app.py
    client.py

tests/
    integration/
    performance/
    smoke/
    unit/
    conftest.py

.github/workflows/
main.py
```

The **tests/** folder contains different types of automated tests:

* **Unit tests** for API endpoints and validation
* **Integration tests** for complete employee and shift workflows
* **Smoke tests** to verify the API is running and responding
* **Performance tests** using Locust to simulate API traffic

---

# Getting Started

## Requirements

* Python
* Astral uv

Install the project dependencies:

```bash
uv sync
```

Install the Git hooks:

```bash
uv run lefthook install
```

Start the development server:

```bash
uv run main.py
```

The API will be available at:

```text
http://127.0.0.1:5000
```

---

# API Endpoints

## Employees

| Method | Endpoint          |
| ------ | ----------------- |
| GET    | `/employees`      |
| POST   | `/employees`      |
| GET    | `/employees/<id>` |
| PUT    | `/employees/<id>` |
| DELETE | `/employees/<id>` |

## Shifts

| Method | Endpoint       |
| ------ | -------------- |
| GET    | `/shifts`      |
| POST   | `/shifts`      |
| GET    | `/shifts/<id>` |
| PUT    | `/shifts/<id>` |
| DELETE | `/shifts/<id>` |

---

# Running Tests

Run the complete test suite:

```bash
uv run pytest
```

Generate a coverage summary:

```bash
uv run task cov
```

Generate an HTML coverage report:

```bash
uv run task coverage-report
```

Run the smoke tests:

```bash
uv run pytest tests/smoke/
```

Run the performance tests:

```bash
uv run task perf
```

Generate a performance report:

```bash
uv run task perf-report
```

---

# Test Coverage

The project currently has **99% test coverage**.

The automated test suite validates:

* REST API endpoints
* Request validation
* CRUD operations
* Database relationships
* Employee and shift workflows
* Error handling
* API availability
* Performance under load

---

# Code Quality

The project uses **Lefthook** to automatically run quality checks before code is committed.

The pre-commit workflow includes:

* Ruff formatting
* Ruff linting
* Automated pytest execution

Run the checks manually:

```bash
uv run ruff format .
uv run ruff check .
```

---

# Continuous Integration

GitHub Actions automatically runs quality checks whenever code is pushed to the repository.

The CI pipeline includes:

* Ruff linting
* Automated test execution
* Continuous validation of the codebase
