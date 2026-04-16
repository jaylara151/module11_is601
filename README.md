# Module 11 IS601 - Calculation Model with SQLAlchemy and Pydantic

## Overview
This project extends the previous module by adding a `Calculation` model using SQLAlchemy and validation using Pydantic schemas. The application supports calculation records with values for `a`, `b`, `type`, and `result`. Testing includes both unit and integration tests, and the CI/CD pipeline runs through GitHub Actions and Docker Hub.

## Features
- SQLAlchemy `Calculation` model
- Pydantic schemas for create/read validation
- Validation for invalid calculation types
- Division by zero protection
- Unit and integration tests
- GitHub Actions workflow
- Docker Hub deployment

## Supported Calculation Types
- add
- sub
- multiply
- divide

## How to Run Locally

### 1. Create and activate virtual environment
```bash
python3 -m venv .venv
source .venv/bin/activate