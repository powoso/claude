# CLAUDE.md

This file provides guidance for AI assistants working with the **powoso/claude** repository.

## Repository Overview

- **Repository**: powoso/claude
- **Status**: Newly initialized repository — no application code, build system, or tests have been added yet.
- **Default branch**: `master`

### Current State

The repository is a blank slate. It contains only this `CLAUDE.md` file. No language, framework, build system, or test runner has been chosen yet.

When the first application code is added, update this file to document:

- The language(s) and framework(s) chosen
- Build, test, and lint commands
- Project structure and key directories
- Dependency management approach

## Project Structure

```
.
├── CLAUDE.md          # This file — AI assistant guidance and project conventions
└── .git/              # Git repository metadata
```

Update this tree as files and directories are added.

## Build & Test Commands

No build or test commands exist yet. When they are added, document them here in the following format:

```
# Example (replace when real commands exist)
npm install          # Install dependencies
npm run build        # Build the project
npm test             # Run tests
npm run lint         # Lint the codebase
```

## Development Workflow

### Branch Naming

- Feature branches **must** follow the pattern: `claude/<description>-<id>`
- The `master` branch is the default integration branch

### Creating a Feature Branch

```bash
git checkout master
git pull origin master
git checkout -b claude/<description>-<id>
```

### Commits

- Write clear, descriptive commit messages that explain **why**, not just what
- Keep each commit focused on a single logical change
- Do not amend published commits — create new commits instead

### Pull Requests

- Push the feature branch and open a PR against `master`
- PR titles should be concise (under 70 characters); use the body for details
- Include a summary of changes and a test plan in the PR description

### Code Quality

- Add linting and formatting configuration as soon as a language/framework is selected
- Add tests alongside new functionality — do not leave testable code untested
- Prefer simple, readable code over clever abstractions

## Conventions for AI Assistants

### General Principles

- **Read before editing**: Always read a file before modifying it to understand existing code and context
- **Minimal changes**: Only make changes that are directly requested or clearly necessary
- **No over-engineering**: Avoid adding abstractions, utilities, or error handling beyond what the current task requires
- **No speculative features**: Do not add code for hypothetical future requirements
- **Keep it simple**: Three similar lines of code are better than a premature abstraction

### Security

- **No OWASP top-10 vulnerabilities**: Do not introduce command injection, XSS, SQL injection, path traversal, or similar issues
- **No secrets in code**: Never commit credentials, API keys, tokens, or `.env` files
- **Validate at boundaries**: Validate user input and external API responses; trust internal code

### Git Practices

- **Never force-push** without explicit user approval
- **Never use `--no-verify`** to skip pre-commit hooks — fix the underlying issue instead
- **Do not commit** generated files, build artifacts, or dependency directories unless the project explicitly requires it
- **Stage files by name** rather than using `git add -A` or `git add .` to avoid accidentally committing sensitive or unwanted files

### Documentation

- **Update this file** when significant architectural decisions are made, new tooling is added, or workflows change
- Do not add comments, docstrings, or type annotations to code you did not change
- Only add comments where the logic is not self-evident

## Sensitive Files — Do Not Commit

The following file patterns should never be committed:

- `.env`, `.env.*` — environment variables / secrets
- `credentials.json`, `*.pem`, `*.key` — credentials and keys
- `node_modules/`, `__pycache__/`, `.venv/` — dependency and cache directories
- Build output directories (`dist/`, `build/`, `out/`, etc.)

Add a `.gitignore` file appropriate to the chosen language/framework as soon as one is selected.
