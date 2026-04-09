# CLAUDE.md — Commentor

This file provides guidance for AI assistants (Claude Code and others) working in the `drsounds/commentor` repository.

## Project Overview

**Repository:** `drsounds/commentor`
**Status:** Early-stage / greenfield — no application code exists yet.

This project is named "commentor", suggesting it is a commenting system or annotation platform. Update this section once the stack and purpose are established.

## Repository State

As of the initial commit, this repository contains only this CLAUDE.md. When source code is added, update the sections below with:

- The chosen language and framework
- Directory layout
- Entry points
- How to build and test
- Environment variables

## Development Branch Convention

| Branch | Purpose |
|---|---|
| `main` | Stable, production-ready code |
| `claude/*` | AI-assisted feature or documentation branches |
| `feat/*` | Feature branches |
| `fix/*` | Bug fix branches |

The designated development branch for Claude Code sessions is created per-task following the pattern `claude/<description>-<id>`.

## Git Workflow

1. **Never push directly to `main`** — always work on a feature branch.
2. Use `git push -u origin <branch>` when pushing a branch for the first time.
3. Write clear, imperative commit messages (e.g. `add user authentication`, `fix comment pagination`).
4. Keep commits focused — one logical change per commit.
5. Retry pushes on network failure with exponential backoff (2 s → 4 s → 8 s → 16 s, max 4 attempts).

## AI Assistant Conventions

### Reading Before Writing
Always read a file before editing it. Do not suggest or apply changes to code that has not been read in the current session.

### Minimal Changes
Make only the changes required to complete the task. Do not refactor surrounding code, add docstrings, or clean up unrelated areas unless explicitly asked.

### No Speculative Abstractions
Prefer straightforward, direct implementations. Do not introduce helpers, utilities, or design patterns in anticipation of future requirements.

### Security
- Validate input at system boundaries (user input, external APIs).
- Do not introduce SQL injection, XSS, command injection, or other OWASP Top 10 vulnerabilities.
- Never commit secrets, credentials, or `.env` files.

### Confirmations Required
Ask the user before taking any of these actions:
- Deleting files or branches
- Force-pushing
- Resetting uncommitted changes
- Pushing to `main`
- Creating a pull request (only create one when explicitly asked)

## File Structure (to be updated)

```
commentor/
├── CLAUDE.md          # This file
└── (source code TBD)
```

Update this tree as the project grows.

## Environment Setup (to be updated)

Document setup steps here once the stack is chosen. Typical sections to add:

```
## Prerequisites
## Installation
## Environment Variables
## Running Locally
## Running Tests
## Building for Production
```

## Testing (to be updated)

Document the test command and conventions once tests exist. AI assistants should always run the test suite after making changes and address any failures before considering a task complete.

## Updating This File

Keep this file current. When adding:
- A new framework or dependency → update "Tech Stack"
- A new directory → update "File Structure"
- A new npm/make/cargo script → add it under "Common Commands"
- A new environment variable → document it under "Environment Variables"
