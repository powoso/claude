# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Repository Overview

- **Repository**: powoso/claude
- **Status**: Newly initialized repository — no application code, build system, or tests have been added yet.
- **Default branch**: `master`

## Project Structure

```
.
├── CLAUDE.md       # This file — AI assistant guidance and project conventions
└── .git/           # Git repository metadata
```

> **Note**: This repository is empty. When adding code, update this section and the sections below to reflect the language(s), framework(s), build commands, test commands, and directory layout chosen.

## Build & Test Commands

No build system or test framework has been configured yet. When one is added, document the commands here:

- **Install dependencies**: _(not yet configured)_
- **Build**: _(not yet configured)_
- **Run tests**: _(not yet configured)_
- **Lint / format**: _(not yet configured)_

## Development Workflow

### Branch Naming

- Feature branches follow the pattern: `claude/<description>-<id>`
- The default branch is `master`

### Commits

- Write clear, descriptive commit messages that explain **why**, not just what
- Keep each commit focused on a single logical change
- Do not amend or rewrite commits that have already been pushed

### Pull Requests

- Push your feature branch and open a PR against `master`
- PR titles should be concise (under 70 characters); use the body for details
- Include a summary of changes and a test plan in the PR description

### Code Quality

- Add linting and formatting configuration as soon as a language/framework is selected
- Add tests alongside new functionality
- Prefer simple, readable code over clever abstractions
- Do not introduce dead code, unused imports, or commented-out blocks

## Conventions for AI Assistants

### Before Making Changes

- **Read before editing**: Always read a file before modifying it
- **Understand context**: Review related files and recent git history to understand the current state before proposing changes
- **Check for existing patterns**: Follow conventions already established in the codebase rather than introducing new ones

### Making Changes

- **Minimal changes**: Only make changes that are directly requested or clearly necessary
- **No over-engineering**: Avoid adding abstractions, utilities, or error handling beyond what the current task requires
- **No speculative features**: Do not add code for hypothetical future requirements
- **Preserve style**: Match the existing code style — indentation, naming conventions, comment patterns

### Security

- **No vulnerabilities**: Do not introduce command injection, XSS, SQL injection, or other OWASP top-10 vulnerabilities
- **No secrets in code**: Never commit credentials, API keys, tokens, or `.env` files
- **Validate at boundaries**: Sanitize user input and external data at system boundaries

### Maintaining This File

- **Keep CLAUDE.md current**: When significant architectural decisions are made, new tooling is added, or the project structure changes, update this file to reflect the latest state
- **Document commands**: Any new build, test, lint, or deploy commands must be recorded in the "Build & Test Commands" section above
