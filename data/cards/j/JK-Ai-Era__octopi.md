# JK-Ai-Era/octopi

⭐ 134 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/JK-Ai-Era/octopi) · [官网](https://octopi-agent.com/en/) · 个人维护 · 中文 README

**可嵌入的 agent 引擎：为产品提供运行时、记忆与治理**

Octopi 定位为可嵌入到自有产品中的 agent 引擎，而非独立应用或编排 DSL：宿主负责身份（Principal）与 IAM，引擎负责会话、Run、记忆、上下文、工具、安全、预算与监督等运行时本体。Agent 以目录形式定义（Markdown 人格与技能文件），记忆/认知/智慧基底存于每 agent 的 SQLite 存储；工具来自内置、宿主注册与 MCP 服务器三类，并受 effectPolicy 治理。提供 CLI 向导（octopi init）、网关与 Web 控制台（octopi serve）、TUI 聊天与 CI 场景的 headless 单次运行（octopi run），退出码与 JSON 摘要可编程消费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可嵌入引擎：宿主持有边界，引擎负责运行时、连续性与治理
- 会话连续性为一等聚合，SQLite 记忆/认知/智慧基底跨会话持久
- 工具三大来源（内置/宿主注册/MCP），effectPolicy 约束工具可触碰范围
- headless 单次运行（octopi run）带结构化退出码契约与 JSON 摘要

## 适用场景

- 在自己的产品中嵌入带会话记忆与治理的 AI agent 运行时
- 通过 CLI 向导或 Web 向导快速搭建个人/组织/多组织部署
- 在 CI 或脚本中 headless 运行 agent 并按退出码处理结果
- 用 Markdown 文件定义和组合 agent 人格与技能

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L34: Octopi is an **embeddable agent engine** — a component you build AI-powered
> L44: Your product ── Principal / Intent / IAM ──► Octopi engine ──► Model, Tools, World
> L50: **Prerequisites**: Node.js ≥ 24.

## 星数曲线

```mermaid
xychart-beta
    title "JK-Ai-Era/octopi 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 94 --> 137
    line [97, 107, 116, 124, 133, 134, 134]
```

2026-11-28 97 → 2026-12-05 134（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6ea1696228dd` · [字段定义](../../DATASET.md)*
