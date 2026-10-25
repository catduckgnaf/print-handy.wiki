# Discord bot setup

Follow the [versioned Discord bot setup guide](https://github.com/catduckgnaf/print-buddy/blob/main/docs/DISCORD-BOT-SETUP.md). It covers application creation, bot permissions, safe token storage and supported configuration.

The complete first-launch, offline verification and troubleshooting expansion is pending in [the setup-guide pull request](https://github.com/catduckgnaf/print-buddy/compare/main...fix/161-discord-setup-guide). Until merged, use the [proposed guide](https://github.com/catduckgnaf/print-buddy/blob/fix/161-discord-setup-guide/docs/DISCORD-BOT-SETUP.md) for those additional steps. This is documentation, not a deployed service change.

Installation prerequisites: [light installer](https://github.com/catduckgnaf/print-buddy/blob/main/docs/INSTALL-LIGHT.md), [standalone bot](https://github.com/catduckgnaf/print-buddy/blob/main/docs/STANDALONE.md), or [Hermes installation](https://github.com/catduckgnaf/print-buddy/blob/main/docs/INSTALL.md).

Keep tokens out of Discord and public issues. Use one token with one owner. Checking the standalone configuration offline must not log into Discord or contact a printer; running the bot is a separate deliberate action. Guided help in Discord: `/print-buddy setup` runs a small-step, resumable setup checklist (the token is never collected in chat, and nothing is written until you reply `apply`), and `/print-buddy debugging` runs read-only, redacted diagnostics. See the [guided setup and debugging guide](https://github.com/catduckgnaf/print-buddy/blob/main/docs/GUIDED-SETUP-DEBUGGING.md).

This wiki entry links to maintained repository documentation instead of duplicating it. Return to [Home](Home).
