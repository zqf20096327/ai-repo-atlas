# JK-Ai-Era/octopi

⭐ 134 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/JK-Ai-Era/octopi) · [官网](https://octopi-agent.com/en/) · 组织维护 · 中文 README

**面向开发者嵌入产品的 agent 运行时引擎**

Octopi 定位为可嵌入的 agent 引擎：宿主产品持有身份与 IAM，引擎提供会话、运行、记忆/认知/智慧基座（SQLite 存储）、上下文管线、工具治理与监督等运行时能力。安装方式为 npm 全局安装 octopi-agent，需 Node.js ≥24；通过 CLI/Web 向导完成初始化，支持 personal/organization/multi-organization 三种部署模式；代理以 Markdown 目录定义人格与技能，并支持宿主注册工具与 MCP 服务器接入。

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

- 会话连续性与学习基座（Memory/Cognition/Wisdom）作为一等对象，存储于每代理 SQLite
- 结构化 Intent 与 Principal 边界：引擎不做权限 NLU，宿主持有 IAM
- 六条可执行不变量（I1-I6）构成宪法式治理，附失效测试
- 工具来源三类：内置 harness 工具、宿主注册、MCP 服务器（名称空间 {serverId}__{toolName}）

## 适用场景

- 在自有产品中嵌入带会话与记忆的 agent 运行时
- 搭建需要多组织隔离与共享知识库的部署
- 为 agent 定义 Markdown 人格与技能并通过 MCP 扩展工具

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L34: Octopi is an **embeddable agent engine** — a component you build AI-powered
> L40: - **The engine keeps the runtime.** Session, Run, memory, context, tools,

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `7fb63d204143` · [字段定义](../../DATASET.md)*
