---
order: 1
verified: 2026-11-30
---


# Install Ohara

Ohara runs as one Docker container. Setup takes about five minutes and happens in the browser.

## What you need

- Docker with Docker Compose.
- A GitHub account or organization that owns the docs repository, and permission to create a GitHub App there.
- A docs repository on GitHub. It can be empty: Ohara shows how to start.

## Start Ohara

1. Download the Compose file, which runs the published image:

   ```bash
   curl -fsSLO https://raw.githubusercontent.com/ntrossat/ohara/main/compose.yml
   ```

2. Set the address people will use to open Ohara, in a `.env` file next to `compose.yml`. It is the only setting:

   ```bash
   echo "OHARA_URL=https://docs.acme.com" > .env
   ```

3. Start it:

   ```bash
   docker compose up -d
   ```

4. Open `OHARA_URL`. Ohara shows the setup page.

## Connect GitHub

1. **Create the GitHub App.** Enter the organization that owns the docs repository, or leave the field empty for a personal account, then click **Create GitHub App**. GitHub shows the app's name and permissions. Confirm.
2. **Install the app.** Pick the docs repository, and the code repositories Ohara should follow. You can add more later.
3. **Choose the docs repository.** Back in Ohara, pick it and click **Use this repository**. With a single repository, Ohara skips this step.
4. **Connect your coding assistant.** Ohara downloads the docs, then shows the command that adds it to Claude Code and the `/ohara:init` command to run in each project. **Open the docs** opens the website.

The app is private: only the account that created it can install it.

## Try it on your computer

Skip the `.env` file to try Ohara at `http://localhost:8000` before you deploy it.

| Feature | On your computer |
|---|---|
| Website and setup | Works |
| Sign-in for coding assistants | Works |
| Updates after a merge | GitHub can't reach your computer, so Ohara asks GitHub for new commits: the docs update within 5 minutes |
| Flags when code changes | Work, within 5 minutes |

To move to a real address later, start over: delete the old app on GitHub, run `docker compose down -v`, set the new `OHARA_URL` in `.env`, and run `docker compose up -d`. Setup then creates a new app.

## Next

- [Deploy to production](deploy.md)
- [Connect your coding assistant](connect-your-coding-agent.md)
- Reference: [Install](../repositories/ohara/install/README.md)
