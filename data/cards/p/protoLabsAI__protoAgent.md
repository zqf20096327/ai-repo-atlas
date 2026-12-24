# protoLabsAI/protoAgent

⭐ 20 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/protoLabsAI/protoAgent) · [官网](https://agent.protolabs.studio) · 组织维护

**本地桌面 agent，把编码任务交给 Claude Code 与 Codex**

一个本地优先、MIT 许可的桌面 agent 应用，通过 Agent Client Protocol（ACP）驱动用户已有的 CLI 编码 agent（Claude Code、Codex 或任意支持 ACP 的 agent），由用户现有的订阅计划执行编码工作。自带计划、跨会话记忆（SQLite 存储）、调度与 Project Manager archetype 流水线（board 卡片→worktree→PR→CI→合并）。支持 git-URL 插件、A2A 1.0 与 OpenAI 兼容 API，无遥测；macOS 构建仅限 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP 驱动 Claude Code、Codex 或任意 ACP CLI agent
- 记忆、知识与任务存于本地 SQLite，可查看与修正
- git-URL 插件系统与 A2A 1.0、OpenAI 兼容 API 接入
- 桌面应用（macOS/Windows/Linux）与 Python 包、Docker 多种运行方式

## 适用场景

- 用一个控制台管理多个 CLI 编码 agent 并查看其计划、工具调用与成本
- 用 Project Manager archetype 跑 board 驱动的自动化开发流水线
- 离线/私有环境下运行无遥测的本地 agent，数据留在本机

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A private, plugin-extensible desktop agent. It plans and remembers, and it gives the coding
> L21: Claude Code and Codex are good at writing code in a session. protoAgent is what sits around them:
> L185: A FastAPI server exposes the operator API and A2A. A LangGraph runtime owns the

## 星数曲线

```mermaid
xychart-beta
    title "protoLabsAI/protoAgent 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-07", "2026-12-24"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-25 19 → 2026-12-24 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `652d1018f0cd` · [字段定义](../../DATASET.md)*
