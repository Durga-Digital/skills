# Klippies

[Klippies](klippies/SKILL.md) helps your assistant create, edit and review editable videos using local or hosted Klippies MCP.

## Get started

In a project with a compatible assistant, install the main skill once.

```bash
npx skills add Durga-Digital/skills --skill klippies
```

If you already use the Klippies shortcut from Studio, you can keep using it. In clients without skill support, use the connected MCP tools directly.

Connect your assistant to Klippies separately. For a local edit, open **Settings → Agents → Connectors** in Klippies and share the intended draft from Studio. For hosted work, connect to your Klippies Cloud workspace. Installing the skill grants no project access and uploads no footage.

## Try a brief

> Klippies, turn this recording into a personal story about why I started and what changed. Keep the draft editable.

> Klippies, review this product demo and tell me where the screenshots get hard to read.

The assistant requests the relevant guide from the connected editor using `get_editing_guide`. The available workflows depend on the server version. No specialist skill installs are required.
