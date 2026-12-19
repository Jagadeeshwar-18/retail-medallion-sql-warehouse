# Contributing Guide

## SQL Conventions
- Follow snake_case naming documented in `02_docs/naming_conventions.md`.
- End all SQL statements with a semicolon (`;`).
- Run `sqlfluff lint 03_scripts/ 04_tests/` before opening a pull request.

## Environment & Security
- Never commit `.env` or hardcoded passwords.
- Use `.env.example` to document any new environment variables.