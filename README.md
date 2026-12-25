# Agent dashboard for Claude Code

[![Test dashboard](https://github.com/vinayaksaxena05/claude-multi-agent-dashboard/actions/workflows/test.yml/badge.svg)](https://github.com/vinayaksaxena05/claude-multi-agent-dashboard/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A page on your own computer that draws your Claude Code agents as a factory floor: who is working, who failed, what they delivered and what it used. It can also run a whole project, from an idea to a release check, with your approval between the stages.

It is made for the [Claude Multi-Agent Engineering scaffold](https://github.com/vinayaksaxena05/claude-multi-agent-engineering), which supplies the agents, the workflow and the safety guard.

## Install

**New project: install the scaffold.** It already includes this dashboard, so there is nothing to download from here.

- [Quick start in Claude Desktop](https://github.com/vinayaksaxena05/claude-multi-agent-engineering#quick-start-claude-desktop-gui)
- [Quick start in a terminal](https://github.com/vinayaksaxena05/claude-multi-agent-engineering#terminal-alternative)
- [Full installation guide](https://github.com/vinayaksaxena05/claude-multi-agent-engineering/blob/main/docs/installation.md)

**Project that has the scaffold but no dashboard, or an older one.** Stop the dashboard if it is running, then copy the `dashboard` folder into the project. This replaces files of the same name:

```powershell
git clone https://github.com/vinayaksaxena05/claude-multi-agent-dashboard
Copy-Item -Recurse -Force claude-multi-agent-dashboard\dashboard D:\Projects\my-project\
```

## Start

From the project folder:

```powershell
node dashboard/server.mjs
```

Open one of the addresses it prints.

- Watching needs only Node 24.2 or later. There are no packages to install.
- Running projects also needs the scaffold, Docker Desktop and a [one-time setup](dashboard/README.md#set-up-the-box-for-projects), because projects run only in a closed Docker box. They use your own Claude plan.
- It was built and tried on Windows 11. Its automated tests also pass on Linux; the box has not been tried on macOS or Linux.

## Read more

- [User guide](dashboard/README.md): every page, common problems, privacy, limits and removal
- [How it works](dashboard/docs/architecture.md) and the [decisions behind it](dashboard/docs)
- [Security review](dashboard/docs/security-review.md)

## Tests

```powershell
node --test "dashboard/*.test.mjs"
```

## License

[MIT](LICENSE), like the scaffold. Not an Anthropic product.
