<p align="center">
  <img src="plugins/motion/assets/ai-kit-card.png" alt="Motion AI Kit: the official Motion skills and MCP server for coding agents" width="100%">
</p>

# Motion AI Kit

The official [Motion](https://motion.dev) skills and MCP server for coding agents. Free, open source (MIT) and with no account or API key.

Motion AI Kit makes Claude Code, Cursor, Codex, VS Code, Windsurf, Gemini CLI and other agents write production-grade animations with Motion (`motion`, `motion/react`, `motion-v`, formerly Framer Motion) and CSS.

```bash
npx motion-ai
```

## What your agent gets

- **Animation best practices.** Hand-written skills by the creator of Motion, on taste and technique, for JavaScript, React and Vue. They cover Motion and plain CSS, and when to use each.
- **Current Motion docs.** The free Motion MCP server searches the full, latest documentation, so your agent never writes against an old API.
- **Examples search.** Find Motion's free examples and read their source.
- **Add a component.** Insert ready-made animated sections into your project.
- **Upgrades.** Move from `framer-motion` to `motion`, or from one Motion version to the next.

## Install

### Every agent

```bash
npx motion-ai
```

Installs Motion's skills and connects the free Motion MCP server for Claude Code, Codex, Cursor, Amp, OpenCode, Gemini CLI, Copilot or any custom agent folder. For Codex, skills install to `.agents/skills/` and MCP configuration to `.codex/config.toml`.

### Skills only

```bash
npx skills add motiondivision/ai-kit
```

### Cursor

Open **Customize** from the sidebar, search the marketplace for **Motion** and install.

### Add the MCP server by hand

The free server is a remote MCP server at `https://mcp.motion.dev`.

```bash
# Claude Code
claude mcp add --transport http motion https://mcp.motion.dev

# Codex
codex mcp add motion --url https://mcp.motion.dev
```

For VS Code, Windsurf and other editors, add a remote (HTTP) server named `motion` with that URL:

```json
{
  "mcpServers": {
    "motion": { "type": "http", "url": "https://mcp.motion.dev" }
  }
}
```

Motion's skills are served by the MCP server, so they stay current without re-running the installer. The source of the free skills is in [`skills/`](skills).

## Motion+

[Motion+](https://motion.dev/plus) members use the Motion+ MCP server instead. It has everything the free server has, plus Performance Doctor audits, the transition editor, CSS spring generation and the source of 450+ premium examples and Motion UI components.

```bash
npx motion-ai --plus
```

## A note on names

Before September 2026, these agent tools were called Motion Studio. [Motion Studio](https://motion.dev/docs/studio) is now a separate visual timeline editor that runs on your own site.

## Links

- [AI Kit docs](https://motion.dev/docs/ai-kit)
- [Install guide](https://motion.dev/docs/ai-kit-install)
- [Motion docs](https://motion.dev/docs)
- [Motion on GitHub](https://github.com/motiondivision/motion)
- [llms.txt](https://motion.dev/llms.txt)

## License

MIT
