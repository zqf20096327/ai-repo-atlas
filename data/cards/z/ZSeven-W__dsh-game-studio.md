# ZSeven-W/dsh-game-studio

⭐ 1,377 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ZSeven-W/dsh-game-studio) · [官网](https://finiking.github.io/dsh-games/wall/) · 个人维护 · 中文 README

**一句话生成小游戏并在侧边栏试玩、发布到 Web 的 MCP 工具包**

以 MCP/DSH 工具集形式提供的游戏生成插件（包名 @zseven-w/dsh-game-studio，版本 0.1.0-rc.14）：用户用一句话描述游戏，agent 基于 2D 俯视或 3D voxel（three.js）模板生成可玩游戏，在侧边栏沙盒面板实时预览；提供 17 个 DSH 工具与 19 个 MCP 工具，覆盖素材生成（OpenAI 图像 API 或 Codex CLI，带花费确认卡）、无头浏览器自动试玩、版本历史、单文件 HTML 导出、微信小游戏（<4MB）导出与 GitHub Pages 发布。运行于 DeepSeek Harness、Codex Desktop、Claude Desktop/Code、Antigravity 等宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个 DSH 工具 / 19 个 MCP 工具，覆盖创建、试玩、出图、导出、发布全流程
- 无头 Chrome/Edge 自动试玩，报告帧率、得分、脚本错误与截图
- 图像生成前先出花费预估确认卡，支持 OpenAI 兼容网关
- 导出 <4MB 微信小游戏包与单文件离线 HTML，一键发布 GitHub Pages

## 适用场景

- 用一句话让 agent 生成一个可玩的小游戏并立刻试玩
- 给游戏换上 AI 生成的美术素材并保留版本回退
- 把做好的游戏导出为微信小游戏或发布到 GitHub Pages 分享

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  Describe a small game in one sentence — play it in the DeepSeek Harness sidebar or build it in Codex / Claude Code 
> L21: Ask the agent for a game in plain words — "a 3D game: a red panda collects bamboo shoots in a forest and dodges wil
> L62: |`game_studio_create`|Create a playable game from the `collector` (2D) or `voxel` (3D) template, build it and show 

## 星数曲线

```mermaid
xychart-beta
    title "ZSeven-W/dsh-game-studio 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1057 --> 1406
    line [1086, 1099, 1121, 1145, 1162, 1178, 1198, 1208, 1214, 1222, 1226, 1242, 1246, 1259, 1262, 1269, 1281, 1284, 1287, 1302, 1314, 1326, 1334, 1344, 1369, 1377, 1377]
```

2026-12-03 1,086 → 2027-01-02 1,377（+291）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `2b9f5e2fa1df` · [字段定义](../../DATASET.md)*
