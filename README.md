# Expo Codex Plugin (Unofficial)

This repo packages an unofficial Expo Codex plugin created by the community.

It bundles the official Expo team skills and Expo MCP configuration, but the plugin package itself is not created, maintained, or endorsed by Expo.

Repository: `https://github.com/jankrom/expo-plugin`

## Repo Layout

- `plugins/expo` - the portable plugin bundle
- `.agents/plugins/marketplace.json` - a workspace marketplace entry for this repo
- `skills-lock.json` - hashes for the bundled Expo skills

## What is included in the plugin (plugins/expo) itself

- Bundled Expo skills in `./skills/`
- Expo MCP configuration in `./.mcp.json`
- Plugin manifest in `./.codex-plugin/plugin.json`

## Fastest Option

If you cloned this repo as the workspace you want to use in Codex, you already have the expected workspace layout:

- `plugins/expo`
- `.agents/plugins/marketplace.json`

Restart Codex, open this workspace, and install or enable the plugin from the local marketplace.

## Install Into Another Workspace

1. Copy `plugins/expo` into the target repo as `$TARGET_REPO/plugins/expo`.
2. Create or update `$TARGET_REPO/.agents/plugins/marketplace.json` so it includes:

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
4. Install or enable the plugin from that workspace marketplace.

## Install Personally

1. Copy `plugins/expo` to `~/.codex/plugins/expo`.
2. Create or update `~/.agents/plugins/marketplace.json` so it includes:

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
        "path": "~/.codex/plugins/expo"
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
4. Install or enable the plugin from your personal marketplace.

## Notes

- Expo's hosted MCP server requires an EAS paid plan.
- For local simulator automation and related local Expo MCP features, Expo currently documents installing `expo-mcp` in your app and running:

```bash
codex mcp add expo-mcp --url https://mcp.expo.dev/mcp
npx expo install expo-mcp --dev
EXPO_UNSTABLE_MCP_SERVER=1 npx expo start
```

## Sources

- Codex plugin install flow: `https://developers.openai.com/codex/plugins/build?install-scope=workspace`
- Expo MCP docs: `https://docs.expo.dev/eas/ai/mcp/`
- Expo skills docs: `https://docs.expo.dev/skills/`
