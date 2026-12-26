# ClarkQAQ/clara

⭐ 3 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ClarkQAQ/clara) · 个人维护 · 中文 README

**终端编码助手与可复用 Go Agent 工具包**

Clara 是一组共享 Go 包的产品集合：Clara Cloud 提供自托管的对话与个人 Agent 工作区（文件、知识空间、自动化，单 Go 服务默认 SQLite），Clara Desktop 是 macOS 桌面应用，Clara Code 是保持终端原生 scrollback 的编码助手，也可作为 ACP Agent 供编辑器客户端调用。产品共享模型 provider、Agent 执行与工具的 Go 包，通过 go run 命令启动，demo 模式无需配置模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个产品（Cloud/Desktop/Code）共享 Go 包：模型 provider、Agent 执行与工具
- Clara Code 保持终端原生 scrollback，并可作为 ACP Agent 接入编辑器
- Clara Cloud 单 Go 服务部署，默认使用 SQLite
- 提供 --demo 模式，用演示模型直接启动

## 适用场景

- 自托管对话与个人 Agent 工作区
- 在终端中探索代码库、规划并执行本地项目改动
- 在编辑器客户端中通过 ACP 调用编码 Agent

## 场景标签

`编码 Agent` `AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Clara brings together a self-hosted workspace for conversation and personal Agents, a macOS desktop app, and a termi
> L29: Explore a codebase, plan changes, and work on a local project while keeping the conversation in your terminal's nat

## 星数曲线

```mermaid
xychart-beta
    title "ClarkQAQ/clara 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bb3e0d9b9d44` · [字段定义](../../DATASET.md)*
