# opencode-config

OpenCode configuration and agent instructions.

## License

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — Attribution-NonCommercial

## Files

- `AGENTS.md` — Base instructions for the opencode agent (tone, tools, safety, workflow)
- `cli.json` — CLI-specific settings
- `opencode.jsonc` — Main opencode configuration

## AGENTS.md

The `AGENTS.md` file defines the agent's behavior:

- **Tools** — Available tools and preferences
- **Tone** — Concise, no preamble, one-word answers when possible
- **Code** — Respect existing conventions, no unnecessary files or comments
- **Safety** — No secrets exposure, no commits without explicit request
- **Skills** — Load skills via the `skill` tool when matched
