<div align="center">
  <img src="assets/header.svg" alt="Hi, I'm Reilly Walter" width="100%" />
</div>

I build fast, practical developer utilities and open-source CLI/MCP tools that remove everyday local environment friction.

---

### About Me

- Maintainer of [**win-dev-doctor (`wdd`)**](https://github.com/reillywalter/win-dev-doctor) — a modular Windows developer diagnostics CLI and zero-dependency stdio MCP server
- Focused on developer experience, Python packaging (`uv`, PyPI, `winget`), and local AI agent tooling (Claude Code, Cursor, VS Code)
- Active in open source — reviewing contributor PRs and contributing fixes across Python and MCP ecosystem repos

---

### Tech Stack

- **Languages:** Python, PowerShell, Bash, SQL
- **CLI & Tooling:** Typer, Rich, psutil, PyInstaller, pytest, Ruff, uv
- **Ecosystems:** Model Context Protocol (MCP), GitHub Actions, Docker, PyPI, winget

---

### Featured Project

#### [win-dev-doctor (`wdd`)](https://github.com/reillywalter/win-dev-doctor)
Fast, modular CLI and zero-dependency stdio MCP doctor for Windows developers.

- **Checks:** 12 auto-discovered checks (`1 file = 1 check` via `pkgutil`) covering `PATH` health, env leaks, `LongPathsEnabled`, Developer Mode symlinks, Git config & `credential.helper`, Node version managers, WSL2, listening dev ports, package caches, and Defender exclusions
- **Auto-fix & Setup:** `wdd fix` (JSON backup + `--rollback`), `wdd setup` (one-command registration for Claude Desktop, Claude Code, Cursor, and VS Code), and `wdd report -o report.html`
- **Distribution:** [PyPI](https://pypi.org/project/win-dev-doctor/) · [Glama](https://glama.ai/mcp/servers/reillywalter/win-dev-doctor) · [MCPServers.org](https://mcpservers.org/servers/reillywalter/win-dev-doctor) · Standalone `wdd-windows-amd64.exe`

```powershell
uvx --from win-dev-doctor wdd check
```

---

### Open Source

- Looking to make your first PR? Check the [`good first issue`](https://github.com/reillywalter/win-dev-doctor/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) tickets in `win-dev-doctor` — adding a check is just one file and a unit test.
- Writing on [Dev.to](https://dev.to/reillywalter) about Windows developer tooling and MCP servers.

---

### Links

- **GitHub:** [@reillywalter](https://github.com/reillywalter)
- **PyPI:** [win-dev-doctor](https://pypi.org/project/win-dev-doctor/)
- **Dev.to:** [dev.to/reillywalter](https://dev.to/reillywalter)
- **Reddit:** [u/reillywalter_dev](https://www.reddit.com/user/reillywalter_dev/)
- **X (Twitter):** [@hjhgf65qatd](https://x.com/hjhgf65qatd)
