# Introduction

!!! note
    - **Add-on:** available on the [Google Workspace™ Marketplace](https://workspace.google.com/marketplace/app/gridshell/656676222795).
    - **Walkthrough:** the article [Bring your own AI agent to Google Sheets](https://medium.com/@ulasevichr/bring-your-own-ai-agent-to-google-sheets-355944b32342) on Medium, with screenshots.
    - **Agent customization:** the article [On AI, financial modeling and the harness](https://medium.com/@ulasevichr/on-ai-financial-modeling-and-the-harness-b928d9aede9a) on Medium, with a [customized tool example](https://github.com/gridshell-app/gridshell/blob/main/examples/colorcode_mcp.py) on GitHub.
    - **Latest server release:** 1.0.0b5 ([PyPI](https://pypi.org/project/gridshell/)). To check yours, run `pip show gridshell`.

## What GridShell is

GridShell gives you a real terminal, live-bound to an open Google Sheets™ spreadsheet.

A terminal inside a spreadsheet may sound like an odd idea. It is also a simple way to turn the AI agent of your choice, including a self-hosted one, into an interactive spreadsheet assistant without building your own add-in from scratch.

<img src="assets/gridshell-sidebar.png" width="640" style="display: block; margin: 0 auto;" alt="GridShell terminal in the Google Sheets sidebar, with an AI agent building a sales dashboard">

## Why choose GridShell

- **Interactive:** immediate feedback without leaving your chat window, and tool calls that can act on the current selection.
- **Flexible:** the AI add-ins built into spreadsheets mostly let you manage skills and a few instruction settings. Some let you connect other services. With GridShell you get the flexibility of the CLI agent that you use (Claude™ Code, Codex™, Antigravity™, OpenCode™, or any other CLI agent that speaks MCP), and even more if you are building your own.
- **Extensible:** the backend is open, so you can [add your own structured tools](library/mcp.md#customizing) on top of the ones [GridShell already provides](library/mcp.md#tools).
- **Two ways to connect to a spreadsheet:** an agent can manipulate the sheet through structured calls, either through the [MCP relay](library/mcp.md) or the [Python client](library/python-client.md). The latter is useful for quick tooling extensions using scripts, e.g. fetching data directly to the sheet. You can also run Python scripts or commands yourself.
- **Local or remote setup:** you can run the GridShell server locally on your laptop or on a remote machine. When deployed remotely, no local installation of Python and a CLI agent is needed. See the [deployment options](library/server.md#three-ways-to-run-the-server).
- **No AI vendor lock-in:** any CLI agent and any model, including a local one. GridShell doesn't run or host a model.

<img src="assets/gridshell-tools.png" width="640" style="display: block; margin: 0 auto;" alt="GridShell tool calls in a spreadsheet">

## Who it's for

GridShell is for those who are not satisfied with the harness customization options and model selection offered by the existing AI add-ins, and who would like to deploy their own customized AI assistant in a spreadsheet. It is also a quick way to test an assistant idea on a real spreadsheet before building a specialized add-in.

To work with GridShell you should be comfortable with the terminal and CLI agents. When deployed locally, you will also need local Python and CLI agent installations.

GridShell is intended for human-in-the-loop workflows inside a spreadsheet. For fully automated workflows across multiple apps, external REST API or MCP integrations are a better choice.

## How the pieces fit together

Using GridShell requires two components running together:

- **The GridShell app** (installed from the [Google Workspace Marketplace](https://workspace.google.com/marketplace/app/gridshell/656676222795)) provides the in-Sheets terminal UI, session management, and settings.
- **A self-hosted server** (the GridShell Python library, installed via PyPI) provides the actual shell and the MCP relay the agent connects to.

The app installs in a few clicks, while the server is something you run yourself, on infrastructure you choose - one per user, never a shared backend GridShell operates on your behalf. It's also open source (MIT), so you can read exactly what it does, adapt it to your own security requirements, or build your own tools on top of it, rather than taking a privacy claim on faith. The app itself, distributed only through the Google Workspace Marketplace, is closed source at this point. See [License](legal/license.md) for the full terms of both, [GridShell App](app/quick-start.md) for installing and using the add-on, and [GridShell Library](library/installation.md) for installing and running the server.

## Security

A GridShell shell is a real one: the agent can run arbitrary code, not just call a fixed set of spreadsheet functions. Don't point it at a spreadsheet, document, or agent/MCP tool you don't otherwise trust - spreadsheet content is something the agent reads and can act on, so treat untrusted content the same way you'd treat any other untrusted input to a coding agent.

Running your own server also adds a small network-facing service on top of that; it requires an auth token by default, even for local use. Deployment specifics, hardening a remote server, and the app's own guardrails (URL Guard, the free-tier deny-list) are covered in [Server: Security & Deployment](library/server.md#security-deployment) and [App Settings & Limitations](app/settings-and-limitations.md).

GridShell is provided as-is, with no warranty of any kind - see the [Terms of Service](legal/terms-of-service.md) for the full terms.

## Where to go next

- [About](about.md) - who develops and maintains GridShell, and why.
- [GridShell App](app/quick-start.md) - install from the Marketplace, connect to a server, run your first shell.
- [GridShell Library](library/installation.md) - install the `gridshell` Python package, run a server, register the MCP relay.
- [Troubleshooting / FAQ](troubleshooting.md)
- [Roadmap](roadmap.md) - what's planned, and what isn't available yet.
- [License](legal/license.md) - MIT for the server/library, closed source for the app.
- [GitHub](https://github.com/gridshell-app/gridshell) · [Contact / Support](support.md)
