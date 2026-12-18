# SummerEngine/summer

⭐ 129 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/SummerEngine/summer) · [官网](https://summerengine.com/) · 组织维护

**供 AI agent 构建与发布游戏的引擎及 MCP/CLI 工具包**

本仓库为 Summer Engine 游戏引擎的 agent 接入层，以 npm 包 summer-engine 提供 MCP server、CLI 与游戏开发技能。agent 通过本地 MCP 工具驱动桌面引擎应用：搭建场景、写脚本、运行游戏、截图、读取报错；登录后可调用云端操作：生成资产（图像、3D、音频、视频）、管理商店、发布、定价、分析、A/B 测试与团队。安装 Summer Engine 桌面应用约 660 MB，需 Node 22+；构建无需登录，云功能需登录并消耗 credits。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP server + CLI + 游戏开发技能打包为单个 npm 包 summer-engine
- 本地 MCP 工具驱动引擎应用：建场景、跑游戏、截图、读错误
- 技能覆盖移动、战斗、多人、VFX、音频、UI、关卡设计等游戏开发知识
- Studio 提供 6 项 agent 权限开关与审批、撤销、活动日志

## 适用场景

- 让 Claude Code/Cursor 等 agent 从模板或提示直接搭出可玩的游戏项目
- 通过对话生成音效、音乐、配音、图像、3D 模型与视频资产并落入项目
- agent 自动完成测试（截图、按键、读调试器）并发布到 summer.games 商店
- 用 .summer/ 项目记忆让新 agent 接续上一次的开发进度

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: ### The game engine built for AI.
> L15: - **Start a game now** (Node 22+): `npx -y summer-engine@latest dev`. It asks before it installs the Summer Engine 
> L47: |**MCP server** (`summer mcp`)|Tools your agent calls to drive the running editor: build scenes, write scripts, pla

## 星数曲线

```mermaid
xychart-beta
    title "SummerEngine/summer 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 107 --> 131
    line [109, 110, 111, 112, 113, 114, 115, 120, 122, 123, 125, 126, 127, 128, 129, 129]
```

2026-11-19 109 → 2026-12-18 129（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `22ea817db684` · [字段定义](../../DATASET.md)*
