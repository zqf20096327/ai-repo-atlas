# SummerEngine/summer

⭐ 123 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/SummerEngine/summer) · [官网](https://summerengine.com/) · 组织维护

**让 AI agent 构建、测试并发布完整游戏的 MCP 服务器、CLI 与技能包**

本仓库并非游戏引擎本体，而是连接层：通过 npm 包 summer-engine 提供 MCP 服务器、游戏开发技能（movement/combat/multiplayer/VFX/UI 等）与 summer CLI，把 Claude Code、Cursor、Codex、Copilot 等 AI 编码 agent 接入 Summer Engine。agent 可构建场景与脚本、运行并截图测试、生成资产、发布到 summer.games 商店并读取分析数据；`.summer/` 项目记忆支持跨会话续作。云端操作与资产生成消耗 credits，发布等操作受 Studio 中六个权限开关约束。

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

- MCP 服务器驱动本地引擎：建场景、写脚本、运行游戏、截图、读报错
- 游戏开发技能库与可搜索的 recipes/模板索引
- Agent 权限开关（六项）与审批链接机制，删除/联系人类默认需确认
- 托管服务器支持无本地安装的资产生成（3D/图像/音频/视频）

## 适用场景

- 用自然语言提示让 agent 从模板开始搭建并运行一个多人游戏
- 让 agent 生成游戏音效、音乐、配音与 3D 资产并放入项目
- 通过 agent 将游戏发布到 summer.games 并回收玩法分析数据

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Any agent builds, tests and publishes a full multiplayer game. MCP server · game-dev skills · `summer` CLI, in one
> L43: Summer Engine is the game engine built for AI. This repo connects your AI coding agent (Claude Code, Cursor, Codex,
> L51: This repo is not the engine itself. The CLI downloads the Summer Engine app for you.

## 星数曲线

```mermaid
xychart-beta
    title "SummerEngine/summer 星数(近 19 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 85 --> 126
    line [90, 88, 95, 101, 102, 103, 106, 107, 109, 110, 111, 112, 113, 114, 115, 120, 122, 123, 123]
```

2026-11-02 90 → 2026-12-05 123（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `0d2d184f7cda` · [字段定义](../../DATASET.md)*
