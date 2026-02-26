# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Repository Overview

- **Repository**: powoso/claude
- **Status**: Newly initialized repository — no application code, build system, or tests have been added yet.

## Getting Started

This repository is empty. When adding code, update this file to reflect:

- The language(s) and framework(s) chosen
- Build and test commands
- Project structure and key directories
- Coding conventions and style guidelines

## Development Workflow

### Branch Naming

- Feature branches should follow the pattern: `claude/<description>-<id>`

### Commits

- Write clear, descriptive commit messages
- Keep commits focused on a single logical change

### Code Quality

- Add linting and formatting configuration as soon as a language/framework is selected
- Add tests alongside new functionality
- Prefer simple, readable code over clever abstractions

## Conventions for AI Assistants

- **Read before editing**: Always read a file before modifying it
- **Minimal changes**: Only make changes that are directly requested or clearly necessary
- **No over-engineering**: Avoid adding abstractions, utilities, or error handling beyond what the current task requires
- **Security first**: Do not introduce command injection, XSS, SQL injection, or other OWASP top-10 vulnerabilities
- **No secrets in code**: Never commit credentials, API keys, or `.env` files
- **Update this file**: When significant architectural decisions are made or new tooling is added, update this CLAUDE.md to keep it current
