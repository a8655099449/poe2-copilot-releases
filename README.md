<p align="center"><img src="assets/logo.png" width="112" alt="PoE2 Copilot Logo"></p>

<h1 align="center">PoE2 Copilot</h1>
<p align="center">《流放之路 2》国服 Windows 构筑工作台</p>
<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>
<p align="center"><a href="https://github.com/a8655099449/poe2-copilot-releases/releases/latest"><strong>下载最新版 · Windows x64</strong></a> · <a href="https://github.com/a8655099449/poe2-copilot-releases/releases">版本历史与更新日志</a></p>

![PoE2 Copilot 构筑工作台，展示示例血法师的装备、属性与技能](assets/screenshots/workbench.webp)

导入角色后，可以在一个窗口里查看装备、属性、技能和天赋。用内置 PoB2 比较构筑变化，或通过 MCP 接入外部 AI，在客户端查看工具调用和任务结果。

## 主要界面

| 角色选择与分享 | 天赋星图 |
| --- | --- |
| [![角色选择页，展示玩家角色标记与复制分享码](assets/screenshots/characters.webp)](assets/screenshots/characters.webp) | [![天赋星图，展示已点亮的节点](assets/screenshots/talent-tree.webp)](assets/screenshots/talent-tree.webp) |
| 切换构筑、标记玩家角色，或复制分享码发给朋友。 | 查看已分配的节点与珠宝，比较加点方案。 |

### AI 活动

连接外部 AI 后，可以查看构筑查询、PoB2 模拟等工具调用，以及 AI 主动上报的计划、进度和结果。下图使用示例任务。

[![AI 活动窗口中的示例构筑体检任务](assets/screenshots/ai-activity.webp)](assets/screenshots/ai-activity.webp)

## 快速开始

1. **安装客户端。** 打开 [最新版下载页](https://github.com/a8655099449/poe2-copilot-releases/releases/latest)，在 **Assets** 中下载 `PoE2-Copilot-Setup-*-x64.exe` 并运行安装。
2. **导入角色。** 打开「角色选择 → 新建角色」，粘贴 WeGame 分享链接、PoB2 分享码或 PoE2 Copilot 角色分享码，也可选择本地角色文件。
3. **查看构筑。** 选中角色进入工作台，查看装备、属性、技能和天赋。右键装备可打开国服市集相关操作。
4. **分享给朋友。** 在角色卡片上点「设为玩家角色」，再点「复制分享码」。对方在「新建角色」中粘贴即可导入。
5. **连接外部 AI。** 在「设置 → 系统与接入」复制 MCP 配置和 AI 接入说明。WorkBuddy 用户在自定义连接器中粘贴配置并启用，回到客户端可在「AI 活动」查看调用记录。

## 更新与校验

- 在「设置 → 应用更新」检查新版本。下载可以转入后台，校验通过后点左侧「设置」上方的「重启并更新」。
- 发行页附带 `.exe.sha256` 文件。可在 PowerShell 执行 `Get-FileHash <安装包路径> -Algorithm SHA256`，把输出与校验文件比对。
