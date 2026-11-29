# AI and Contributor Workflow

NOVA may be developed with help from multiple AI tools. This document keeps the repository as the single source of truth and reduces conflicting edits.

## Source of truth

- GitHub repository: `DC6541/NOVA`
- Default branch: `main`
- Keep `main` stable. Work on short-lived feature branches and merge reviewed changes.

## Suggested ownership

| Area | Primary responsibility |
|---|---|
| Architecture and integration | Project maintainer / ChatGPT |
| Focused module implementation | Assigned coding assistant |
| Research and independent review | Separate reviewer assistant |
| Local debugging and execution | Developer in the project environment |

These are working roles, not exclusive permissions. One contributor should own a file or module at a time.

## Rules for parallel AI work

1. Assign each contributor a specific task, module, and file list.
2. Share the relevant architecture and interface contracts before implementation.
3. Do not let two assistants edit the same files concurrently.
4. Ask contributors to report changed files, design choices, dependencies, tests run, and known limitations.
5. Review diffs before merging. Do not merge generated code solely because it compiles.
6. Integrate one module at a time and run the full relevant test suite.

## Branch and commit conventions

- Branch examples: `feat/local-memory`, `feat/voice-input`, `fix/tool-validation`, `docs/update-roadmap`.
- Use concise imperative commit messages, e.g. `Add typed tool registry`.
- Keep pull requests focused and explain how to test them.

## Definition of done

A change is ready when it:
- Matches the agreed interface and architecture.
- Includes or updates tests where practical.
- Does not introduce secrets or unnecessary personal data.
- Respects the permission and privacy rules.
- Documents setup changes and known limitations.
