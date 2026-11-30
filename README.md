---
verified: 2026-11-30
---

# Ohara - The Tree of Knowledge

**Write your docs your way. Ohara handles the rest.**

AI keeps your docs up to date. You approve every change.

![The Ohara flow](resources/ohara-flow.mp4)

**Ohara is one source of truth for your company's documentation, kept up to date without effort.** AI agents import your docs from Confluence, Jira, Google Drive, or Markdown into one GitHub repository, and keep them in sync with your sources, through an approval workflow. Ohara serves them to your team on a website, and to your agents over MCP.

*You are reading Ohara now: this site runs on it.*

## Why teams use Ohara

- **Every doc and guideline lives in one place.** AI agents import what you already have.
- **The assistant updates the docs in the same change as the code.** Ohara flags the pages that fall behind.
- **Decisions reach the code in minutes.** Write an architecture or product guideline once, and merge it. Every assistant, in every project, follows it on its next task: they read the guidelines from Ohara, not from copies in each repository.

## Start

Ohara is open source, and either way your docs stay in your GitHub repository.

| | Hosted | Self-hosted |
|---|---|---|
| Who runs it | We do | You do, on your own servers |
| To install | Nothing | One Docker container |
| Price | One price for the whole team | Free |

### Hosted

1. Sign in with GitHub at [oharadocs.com](https://oharadocs.com).
2. Name your library and subscribe.
3. Install the GitHub App on your docs repository.

It runs in the United States, Europe, or Asia, with no fees per user or per reader. See the [pricing](https://oharadocs.com/pricing).

### Self-hosted

1. **Start Ohara.** Download `compose.yml` and run it:

   ```bash
   curl -fsSLO https://raw.githubusercontent.com/ntrossat/ohara/main/compose.yml && docker compose up -d
   ```

2. **Connect GitHub.** Open `http://localhost:8000`. The setup page creates a GitHub App, installs it on your docs repository, and opens the website.
3. **Connect your coding assistant,** then run `/ohara:init` in each project:

   ```bash
   claude mcp add --transport http ohara <OHARA_URL>/mcp
   ```

For a team, give Ohara a public address first: see [Install Ohara](documentation/install-ohara.md).

## Next

| You want to | Read |
|---|---|
| Use Ohara from Claude Code or another coding assistant, and set up each project | [Connect your coding assistant](documentation/connect-your-coding-agent.md) |
| Ask questions from claude.ai, ChatGPT, or another chat app | [Connect a chat app](documentation/configure-your-ai-assistant.md) |
| Bring in docs from Confluence, Jira, Google Drive, or Markdown | [Import existing docs](documentation/import-existing-docs.md) |
| Run it on a server your team can reach | [Deploy to production](documentation/deploy.md) |
| Choose who can read and who can propose changes | [Access](repositories/ohara/configure/access.md) |

## About this site

This site is the Ohara project's own docs, served by Ohara. The folder tree is the menu.

| Folder | Holds |
|---|---|
| `documentation/` | Guides, step by step: install, deploy, connect coding assistants and chat apps, import docs |
| `guidelines/` | Engineering guidelines every project follows |
| `design/` | Brand, style guide, UI kit, and design tokens |
| `repositories/ohara/` | Product docs, synced from the [ohara code repository](https://github.com/ntrossat/ohara) |

## License

[Apache-2.0](https://github.com/ntrossat/ohara/blob/main/LICENSE)
