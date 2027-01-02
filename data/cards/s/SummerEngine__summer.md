# SummerEngine/summer

⭐ 138 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/SummerEngine/summer) · [官网](https://summerengine.com/) · 组织维护

**让 AI agent 构建、测试、发布完整游戏的 MCP 服务与 CLI**

Summer Engine 是面向 AI 的游戏引擎，本仓库提供 npm 包 summer-engine（MCP server、CLI 和技能）把 AI 编码 agent 连接到引擎：通过 MCP 工具驱动编辑器建场景、写脚本、运行游戏、截图、读错误，登录后可生成资产、访问资产库、管理商店、发布、定价与分析。支持托管云端 MCP 与本地引擎服务两种连接方式，含六个 agent 权限开关与审批流程；构建不需登录，云端生成消耗 credits。需 Node 22+，引擎桌面应用约 660 MB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP server 工具驱动本地编辑器：建场景、写脚本、运行游戏、截图、读错误
- 支持 Claude Code、Codex、Cursor 等多种 agent 的托管与本地 MCP 接入
- 六个 agent 权限开关与审批链接机制控制 agent 可执行的操作
- `.summer/` 项目记忆让新 agent 接续之前的项目进度

## 适用场景

- 让 AI agent 从模板或概念图开始构建多人游戏
- 通过自然语言让 agent 生成图像、3D、音频等游戏资产
- 让 agent 将游戏发布到 summer.games 商店并查看玩家分析数据

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: ### The game engine built for AI.
> L5: **Any agent builds, tests and publishes a full multiplayer game. MCP server · game-dev skills · `summer` CLI, in one
> L43: Summer Engine is the game engine built for AI. This repo connects your AI coding agent (Claude Code, Cursor, Codex,

## 星数曲线

```mermaid
xychart-beta
    title "SummerEngine/summer 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 122 --> 139
    line [123, 125, 126, 127, 128, 129, 130, 131, 132, 133, 134, 135, 137, 138, 138]
```

2026-12-04 123 → 2027-01-02 138（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `8b72948b4fe2` · [字段定义](../../DATASET.md)*
