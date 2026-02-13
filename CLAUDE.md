# CLAUDE.md — AI Assistant Guide for StData

## Project Overview

**StData** is a Stata dataset tools project. It provides tooling for working with Stata `.dta` dataset files.

- **License**: Apache 2.0
- **Author**: Hua Peng
- **Repository**: `huapeng01016/StData`

## Repository Structure

```
StData/
├── LICENSE          # Apache 2.0 license
├── README.md        # Project description
└── CLAUDE.md        # This file — AI assistant guide
```

This project is in its early stages. No source code, build system, or tests have been added yet.

## Development Status

- No build system configured (no Makefile, package.json, pom.xml, setup.py, Cargo.toml, etc.)
- No source code directories (no src/, lib/, tests/)
- No CI/CD pipelines configured
- No linting or formatting configuration
- No dependency management files
- No `.gitignore` file

## Conventions for AI Assistants

### General Guidelines

- Read existing code before proposing changes.
- Keep changes minimal and focused on what is requested.
- Do not add unnecessary abstractions, error handling, or features beyond what is asked.
- Follow whatever language conventions and style are established as the project grows.

### Git Practices

- Write clear, concise commit messages describing **why** the change was made.
- Commit only relevant files; avoid committing secrets, credentials, or large binaries.
- Do not force-push or amend commits without explicit permission.

### When Source Code Is Added

As the project evolves, update this file to document:

1. **Language and runtime** — what language(s) and version(s) are used
2. **Build commands** — how to build the project
3. **Test commands** — how to run the test suite
4. **Lint/format commands** — how to check and fix code style
5. **Project layout** — what each directory contains
6. **Key architecture decisions** — patterns, data flow, module boundaries
7. **Dependencies** — how to install and manage them
