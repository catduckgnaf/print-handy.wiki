# Discord bot setup

Follow the [versioned Discord bot setup guide](https://github.com/catduckgnaf/print-handy/blob/main/docs/DISCORD-BOT-SETUP.md). It covers application creation, bot permissions, safe token storage and supported configuration, including the first launch and health checks.

Installation prerequisites: [Docker](https://github.com/catduckgnaf/print-handy/blob/main/docs/DOCKER.md), [standalone bot](https://github.com/catduckgnaf/print-handy/blob/main/docs/STANDALONE.md), or [Hermes installation](https://github.com/catduckgnaf/print-handy/blob/main/docs/INSTALL.md).

Keep tokens out of Discord and public issues. Use one token with one owner. Checking the standalone configuration offline must not log into Discord or contact a printer; running the bot is a separate deliberate action. Guided help in Discord: `/print-handy setup` runs a small-step, resumable setup checklist (the token is never collected in chat, and nothing is written until you reply `apply`), and `/print-handy debugging` runs read-only, redacted diagnostics. See the [guided setup and debugging guide](https://github.com/catduckgnaf/print-handy/blob/main/docs/GUIDED-SETUP-DEBUGGING.md).

This wiki entry links to maintained repository documentation instead of duplicating it. Return to [Home](Home).
