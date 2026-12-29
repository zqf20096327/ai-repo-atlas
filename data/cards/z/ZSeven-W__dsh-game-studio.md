# ZSeven-W/dsh-game-studio

⭐ 1,344 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ZSeven-W/dsh-game-studio) · [官网](https://finiking.github.io/dsh-games/wall/) · 个人维护 · 中文 README

**一句话生成小游戏并在侧栏游玩的 agent 插件**

面向 DeepSeek Harness/Codex/Claude 等 agent 环境的游戏生成插件：用自然语言描述即从 2D 或 3D 体素模板构建可玩游戏，沙盒侧栏实时预览，agent 工具覆盖美术生成（OpenAI 图像 API 或 Codex CLI，消费前弹审批卡）、无头浏览器自动试玩、版本回滚、单文件 HTML 导出、微信小游戏导出与上传、GitHub Pages 发布及局域网/Cloudflare 临时分享。提供 16 个 agent 工具，游戏导出后可脱离 agent 独立游玩。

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

- 16 个 agent 工具：创建、构建、试玩、美术、版本、导出、分享、发布
- OpenAI 图像 API 或本地 Codex CLI 生成美术候选，消费前需审批
- 无头 Chrome/Edge 自动试玩并报告帧率、得分、错误与截图
- 导出 <4MB 微信小游戏包与零网络请求的单文件 HTML

## 适用场景

- 用一句话快速生成一个可玩的 2D/3D 小游戏
- 给生成的游戏换上 AI 美术素材
- 一键把游戏发布到 GitHub Pages 或微信小游戏
- 手机扫码试玩并分享给朋友

## 场景标签

`代码生成` `图像生成` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Describe a small game in one sentence — play it in the DeepSeek Harness sidebar or build it in Codex / Claude Code 
> L6:  16 agent tools &bull; DSH + Codex Desktop + Claude Desktop/Code + Antigravity &bull; 2D and 3D voxel templates &bul
> L21: Ask the agent for a game in plain words — "a 3D game: a red panda collects bamboo shoots in a forest and dodges wil

## 星数曲线

```mermaid
xychart-beta
    title "ZSeven-W/dsh-game-studio 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 975 --> 1377
    line [1008, 1060, 1086, 1099, 1121, 1145, 1162, 1178, 1198, 1208, 1214, 1222, 1226, 1242, 1246, 1259, 1262, 1269, 1281, 1284, 1287, 1302, 1314, 1326, 1334, 1344, 1344]
```

2026-11-30 1,008 → 2026-12-29 1,344（+336）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2fa64082bf32` · [字段定义](../../DATASET.md)*
