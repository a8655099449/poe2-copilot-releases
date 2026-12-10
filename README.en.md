<p align="center"><img src="assets/logo.png" width="112" alt="PoE2 Copilot logo"></p>

<h1 align="center">PoE2 Copilot</h1>
<p align="center">A Windows build workbench for the China realm of Path of Exile 2</p>
<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>
<p align="center"><a href="https://github.com/a8655099449/poe2-copilot-releases/releases/latest"><strong>Download the latest version · Windows x64</strong></a> · <a href="https://github.com/a8655099449/poe2-copilot-releases/releases">Release history and notes</a></p>

![PoE2 Copilot workbench with an example Blood Mage's equipment, stats and skills](assets/screenshots/workbench.webp)

Import a character to see its equipment, stats, skills, and passive tree in one window. Compare build changes with the bundled PoB2 engine, or connect an external AI client via MCP and follow its tool calls and task results in the app.

## Screenshots

| Characters and share codes | Passive tree |
| --- | --- |
| [![Character picker with a player marker and a copy share code button](assets/screenshots/characters.webp)](assets/screenshots/characters.webp) | [![Passive tree with allocated passives](assets/screenshots/talent-tree.webp)](assets/screenshots/talent-tree.webp) |
| Switch builds, mark your player character, or copy a share code for a friend. | Inspect allocated passives and jewels and compare different allocations. |

### AI Activity

Connect an external AI client to see build inspection and PoB2 simulation calls, along with the plans, progress, and results the client reports. The screenshot shows an example task.

[![AI Activity window showing an example build review](assets/screenshots/ai-activity.webp)](assets/screenshots/ai-activity.webp)

## Getting started

1. **Install the app.** Open the [latest release](https://github.com/a8655099449/poe2-copilot-releases/releases/latest), download `PoE2-Copilot-Setup-*-x64.exe` under **Assets**, and run it.
2. **Import a character.** Open Characters → New Character (角色选择 → 新建角色). Paste a WeGame share link, a PoB2 code, or a PoE2 Copilot character code, or choose a local character file.
3. **Open the workbench.** Select a character to inspect its equipment, stats, skills, and passives. Right-click an item for China realm trade actions.
4. **Share a character.** Mark it as your player character (设为玩家角色), then choose Copy Share Code (复制分享码). The recipient can paste the code in New Character.
5. **Connect an AI client.** In Settings → System & Connections (设置 → 系统与接入), copy the MCP configuration and connection guide. In WorkBuddy, paste and enable the configuration under Custom Connectors. Open AI Activity (AI 活动) in PoE2 Copilot to see calls.

## Updates and checksums

- Use Settings → App Updates (设置 → 应用更新) to check for updates. Downloads can continue in the background. When verification finishes, choose Restart and Update (重启并更新) above Settings in the sidebar.
- Each release includes an `.exe.sha256` file. In PowerShell, run `Get-FileHash <installer-path> -Algorithm SHA256` and compare the result with that file.
