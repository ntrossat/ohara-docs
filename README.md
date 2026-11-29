---
verified: 2026-11-29
---


# Ohara - The Tree of Knowledge

**Write your docs your way. Ohara handles the rest.**

AI keeps your docs up to date. You approve every change.

![The Ohara flow](resources/ohara-flow.mp4)

**Ohara is one source of truth for your company's documentation, kept up to date without effort.** AI agents import your docs from Confluence, Jira, Google Drive, or Markdown into one GitHub repository, and keep them in sync with your sources, through an approval workflow. Ohara serves them to your team on a website, and to your agents over MCP.

Ohara is open source. It runs on your own servers, and your docs stay in your GitHub repository.

*You are reading Ohara now: this site runs on it.*

## Why teams use Ohara

- **Every doc and rule lives in one place.** AI agents import what you already have.
- **The assistant updates the docs in the same change as the code.** Ohara flags the pages that fall behind.
- **Decisions reach the code in minutes.** Write an architecture or product rule once, and merge it. Every assistant, in every project, follows it on its next task: they read the rules from Ohara, not from copies in each repository.

## Quick setup

1. **Start Ohara.** Download `compose.yml` and run it:

   ```bash
   curl -fsSLO https://raw.githubusercontent.com/ntrossat/ohara/main/compose.yml && docker compose up -d
   ```

   It opens on `http://localhost:8000`. For a public address, set `OHARA_URL` in a `.env` file next to `compose.yml`.

2. **Connect GitHub.** Open `OHARA_URL`. The setup page creates a GitHub App, installs it on your docs repository, and opens the website.
3. **Connect your coding assistant,** then run `/ohara:init` in each project:

   ```bash
   claude mcp add --transport http ohara <OHARA_URL>/mcp
   ```

See [Install](repositories/ohara/install/README.md) for HTTPS, local runs, and the GitHub App's permissions.

## Hosted

Ohara is free to self-host, any day. Hosted, we run it for you, with nothing to install: sign in with GitHub, name your library, and install the GitHub App. It runs in the United States, Europe, or Asia, at one price for the whole team, with no fees per user or per reader. Access is by invitation: join the waitlist at [oharadocs.com](https://oharadocs.com) and see the [pricing](https://oharadocs.com/pricing).

## Authentication

Ohara uses GitHub sign-in only. There are no Ohara accounts or passwords to manage.

Ohara copies the access rights of the docs repository on GitHub:

- **Public repository:** everyone can read the docs, without signing in.
- **Private repository:** only people who can read the repository can read the docs.
- **Proposing a change** needs write access to the repository.

To give someone access, add them to the repository on GitHub. To remove access, remove them there: they lose access within 5 minutes.

The same rules apply on the website, in coding assistants, and in claude.ai and ChatGPT.

## Add an existing code repository

1. **Run `/ohara:init` in the project** from your coding assistant. It:

   - checks that the GitHub App is installed on the repository, and opens the app's settings on GitHub when it isn't, so you can add it. Ohara only reads the repository, and never writes to it;
   - finds the rules and docs that apply to the project;
   - adds the Ohara server to `.mcp.json`, so the whole team gets it;
   - writes `.claude/rules/ohara.md`, which Claude Code loads like `CLAUDE.md` (other agents: a section of `AGENTS.md`), with those pages and the workflow;
   - allows the read-only Ohara tools in `.claude/settings.json`, so only proposals ask for confirmation.

   Running it again is safe: it replaces its own earlier setup.

2. **Optional: keep the docs next to the code.** Add a `.ohara.yml` at the root of the repository:

   ```yaml
   docs:
     - docs
   ```

   Ohara shows those docs under `repositories/<repository name>/`, and syncs them on each push to the default branch.

See [Code repositories](repositories/ohara/configure/code-repositories.md) for the details.

## Import existing documentation

Ohara imports docs from Confluence, Jira, Google Drive, GitHub, files, and URLs, from a coding assistant or a chat app.

1. **Connect the tool that holds the docs,** such as Confluence or Google Drive, next to Ohara.
2. **Ask for the import.** In Claude Code, run `/ohara:ingest` and name the sources. In claude.ai or ChatGPT, ask, for example: "Import the Engineering space from Confluence into Ohara."
3. **Approve the plan.** The assistant maps what already exists and proposes a structure.
4. **Review and merge the pull requests.** It opens one per folder or topic. Each lists its sources and the secrets and personal data it removed.

Importing needs write access to the docs repository. See [Configure your AI assistant](documentation/configure-your-ai-assistant.md) to connect claude.ai, ChatGPT, or another chat app.

## About this site

This site is the Ohara project's own docs, served by Ohara. The folder tree is the menu.

| Folder | Holds |
|---|---|
| `guidelines/` | Engineering rules every project follows |
| `repositories/ohara/` | Product docs, synced from the [ohara code repository](https://github.com/ntrossat/ohara) |
| `design/` | Brand, style guide, UI kit, and design tokens |
| `documentation/` | Step-by-step guides: install, deploy, connect agents and chat apps, import docs |
| `references/` | Reference material, such as the FastAPI user guide |

## License

[Apache-2.0](https://github.com/ntrossat/ohara/blob/main/LICENSE)
