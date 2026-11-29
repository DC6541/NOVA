# NOVA

**A privacy-first personal AI assistant for Windows, with Android support planned.**

NOVA is an evolving personal assistant project. The first milestone is a small, reliable Windows prototype; voice interaction, local AI, memory, and carefully permissioned automation will be added in stages.

> **Project status:** Foundation stage — architecture and repository scaffolding only. No working assistant has been implemented yet.

## Project goals

- **Local-first:** Prefer local processing and storage where practical.
- **Permission-based automation:** Ask before sensitive, destructive, or consequential actions.
- **Transparent actions:** Explain what NOVA is about to do and report what actually happened.
- **Modular design:** Keep the model, memory, voice, interface, and operating-system tools separate.
- **Cross-platform direction:** Build Windows first; explore Android after the core is stable.

## Planned architecture

1. **Interface** — desktop UI and voice interaction.
2. **Orchestrator** — interprets requests, plans tasks, calls approved tools, and verifies results.
3. **AI runtime** — initially evaluate a local model; optional online services may be added behind explicit settings.
4. **Memory** — user-controlled local preferences and conversation/task context.
5. **Tool layer** — narrowly scoped Windows actions with permission checks.
6. **Privacy and policy layer** — controls what data may leave the device and which actions need confirmation.

See [Architecture](docs/ARCHITECTURE.md) and [Roadmap](docs/ROADMAP.md).

## Repository layout

```text
NOVA/
├── docs/                 # Architecture, roadmap, contributor workflow
├── src/nova/             # Python application package (implementation to come)
│   ├── core/
│   ├── memory/
│   ├── voice/
│   ├── tools/
│   └── desktop/
└── tests/                # Automated tests
```

## Development status

The repository currently contains planning documents and starter package folders. Dependencies and runtime setup will be selected when the first implementation milestone is defined.

## Safety and privacy principles

- Never commit API keys, passwords, tokens, private conversation exports, or personal data.
- Keep secrets in local environment variables or an ignored `.env` file; provide only placeholders in examples.
- Do not give the assistant unrestricted shell, filesystem, or administrator access.
- Require confirmation for deletion, external sharing, software installation, security changes, and other high-impact operations.
- Treat model output and content from websites/files as untrusted input; validate tool arguments and constrain tool permissions.
- Make cloud use explicit: information submitted to an online provider may be processed by that provider.

## Contributing

See [AI and contributor workflow](docs/AI_WORKFLOW.md). Keep changes focused, use feature branches, and run relevant tests before merging.

## License

No license has been selected yet. Until one is added, standard copyright applies; do not assume this repository is open source.
