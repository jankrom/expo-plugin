# Expo Codex Plugin (Unofficial)

This is an unofficial Codex plugin created by the community.

It bundles the official Expo team skills and Expo MCP configuration, but the plugin package itself is not created, maintained, or endorsed by Expo.

Repository: `https://github.com/jankrom/expo-plugin`

## What is included

- Bundled Expo skills in `./skills/`
- Expo MCP configuration in `./.mcp.json`
- Plugin manifest in `./.codex-plugin/plugin.json`

## Prerequisites

- Codex with plugin support
- An EAS paid plan if you want to use Expo's hosted MCP server

For local simulator automation and other local Expo MCP capabilities, Expo currently documents installing `expo-mcp` in your app and starting the dev server with:

```bash
codex mcp add expo-mcp --url https://mcp.expo.dev/mcp
npx expo install expo-mcp --dev
EXPO_UNSTABLE_MCP_SERVER=1 npx expo start
```

## Install In A Workspace

These steps follow OpenAI's current Codex plugin docs for workspace-scoped installs.

1. Copy this plugin into your repo at `$REPO_ROOT/plugins/expo`.

```bash
mkdir -p ./plugins
cp -R /absolute/path/to/expo-plugin/plugins/expo ./plugins/expo
```

2. Add or update `$REPO_ROOT/.agents/plugins/marketplace.json` so it points to `./plugins/expo`.

```json
{
  "name": "expo-unofficial-local",
  "interface": {
    "displayName": "Expo Plugin (Unofficial)"
  },
  "plugins": [
    {
      "name": "expo",
      "source": {
        "source": "local",
        "path": "./plugins/expo"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Developer Tools"
    }
  ]
}
```

3. Restart Codex.

4. In Codex, install or enable the plugin from that marketplace.

## Install Personally

If you want to use it outside a single repo, use a personal marketplace instead.

1. Copy the plugin into `~/.codex/plugins/expo`.

```bash
mkdir -p ~/.codex/plugins
cp -R /absolute/path/to/expo-plugin/plugins/expo ~/.codex/plugins/expo
```

2. Add or update `~/.agents/plugins/marketplace.json`.

```json
{
  "name": "expo-unofficial-local",
  "interface": {
    "displayName": "Expo Plugin (Unofficial)"
  },
  "plugins": [
    {
      "name": "expo",
      "source": {
        "source": "local",
        "path": "~/path/to/expo-plugin/plugins/expo"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Developer Tools"
    }
  ]
}
```

3. Restart Codex.

4. Install or enable the plugin from that personal marketplace.

## How To Use It

- Ask Codex for Expo help and it can use the bundled Expo skills automatically when relevant.
- Use Expo MCP-backed tasks for docs, EAS, and related workflows after the MCP server is available in your Codex setup.
- If you update the plugin files, restart Codex so the local install picks up the changes.

## Sources

- Codex plugin install flow: `https://developers.openai.com/codex/plugins/build?install-scope=workspace`
- Expo MCP docs: `https://docs.expo.dev/eas/ai/mcp/`
- Expo skills docs: `https://docs.expo.dev/skills/`