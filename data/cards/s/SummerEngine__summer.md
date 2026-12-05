# SummerEngine/summer

⭐ 123 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/SummerEngine/summer) · [官网](https://summerengine.com/) · 组织维护

**给 AI agent 接入游戏引擎的 MCP 服务器与 CLI**

Summer Engine 官方连接层：通过 MCP 服务器、游戏开发 skills 和 `summer` CLI 把用户的 AI 编码 agent（Claude Code、Cursor、Codex 等）接入 Summer Engine。agent 可构建场景、写脚本、运行测试、截图读错，登录后还可生成资产、发布到 summer.games、读分析数据。含六项 agent 权限开关、审批链接与操作日志；构建无需登录，云端功能需账号与积分。仓库本身不含引擎，CLI 按需下载约 660 MB 的桌面应用，需 Node 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器驱动运行中的编辑器：建场景、写脚本、运行游戏、截图、读错误
- 游戏开发 skills 覆盖移动、战斗、多人、VFX、音频、UI、关卡设计等
- `.summer/` 项目记忆让新 agent 接续上次进度
- 六项 agent 权限开关与审批/撤销机制

## 适用场景

- 让 Claude Code 或 Cursor 通过 MCP 直接在引擎里搭建并测试游戏
- 由 agent 生成音效、图像、3D 模型等资产并放入项目
- 通过 agent 把游戏发布到 summer.games 并读取玩家分析

## 场景标签

 · 领域:游戏开发/AI agent 基础设施

## 证据(README 行号)

> L1: # Summer Engine: MCP server, CLI and skills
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
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `728e9b109d10` · [字段定义](../../DATASET.md)*
