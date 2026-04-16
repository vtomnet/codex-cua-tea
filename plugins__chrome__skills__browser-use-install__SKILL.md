---
name: browser-use-install
description: Install or refresh the Browser Use native host for the Chrome-backed Browser Use surface.
---

# Browser Use Install

Use this skill for Browser Use native-host install or repair work that belongs with the Chrome surface.

## Install

Use the `node_repl` MCP by calling its `js` tool. You MUST use the MCP. Do NOT run `node` directly to install. Import the named `install` function from the Chrome plugin root's `scripts/installManifest.mjs`, then call it.

```js
const { install } = await import("<plugin root>/scripts/installManifest.mjs");
await install();
```

Replace `<plugin root>` with the absolute path to the Chrome plugin root.

## Node REPL Unavailable

If the normal install path cannot run because the `node_repl` MCP is unavailable, install Node REPL before retrying Browser Use installation:

1. Use the install skill from the Superapp plugin: `superapp-environment:superapp-environment-installer`.
2. If the user does not have the Superapp plugin currently installed and in config.toml, succinctly prompt them to install the Superapp plugin first.
3. Once the Superapp install steps are complete, tell the user to start a new thread. Codex cannot pick up newly installed MCPs in the same thread.
