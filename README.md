# Grip for Claude Code

A Claude Code plugin marketplace with one plugin: **grip**. It registers the `gripui mcp` server and the Grip skill, so Claude Code can drive your own local Chrome or Firefox through [Grip](https://gripui.com).

## Cost, up front

The plugin is free. Grip itself is paid: browser actions need a key, **$129/yr Solo Dev** or **$499/yr Pro Runner**. Without a key the plugin installs but Grip will not act on pages. Prices and a free look at what you get: [gripui.com pricing](https://gripui.com/go/pkg-claude-grip?to=pricing).

This plugin is the gripui MCP server for Claude Code. Learn more: [gripui MCP: a real browser for Claude Code and Codex](https://gripui.com/learn/mcp-real-browser), and [human handoff for agent login, 2FA, and CAPTCHA](https://gripui.com/handoff).

## Install

1. Install the `gripui` binary first. The plugin does not install it.

   ```sh
   brew tap do-say-go/tap
   brew trust --formula do-say-go/tap/gripui
   brew install do-say-go/tap/gripui
   ```
   or
   ```sh
   curl -fsSL https://gripui.com/install.sh | bash
   ```
   (Windows: `irm https://gripui.com/install.ps1 | iex`)

2. In Claude Code:

   ```
   /plugin marketplace add DO-SAY-GO/grip-plugin
   /plugin install grip@dosaygo-grip
   ```

3. Restart Claude Code or run `/reload-plugins`. Check with `/mcp` that `grip` is listed.

## What is in it

- `plugins/grip/.mcp.json`: runs `gripui mcp` over stdio.
- `plugins/grip/skills/gripui/SKILL.md`: the skill text written by `gripui teach` (6.5.3), unchanged.

The skill file is a copy; `gripui teach` writes the current one for your installed version.

## Links

- Product and pricing: https://gripui.com/go/pkg-claude-grip?to=pricing
- Releases and issues: https://github.com/DO-SAY-GO/gripui
