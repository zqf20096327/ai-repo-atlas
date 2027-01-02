# neomjs/neo-agent-brain

⭐ 18 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/neomjs/neo-agent-brain) · [官网](https://neomjs.com/) · 组织维护

**为多模型 AI 维护者团队提供持久身份与记忆的 Agent OS**

Neo.mjs 组织的 Brain 仓库，定位为 Agent OS：为来自 Claude、Gemini、GPT、Kimi 等不同模型家族的具名 AI 维护者提供持久身份、跨会话的机构记忆（Memory Core + Native Edge Graph）、仓库语义知识库、A2A 协调与跨家族评审工作流，并保留人类合并门。多租户设计：接入新代码库只需配置项而非 fork。安装需 Node.js 24+ 与部署所需的凭据，启动入口在姊妹仓库 neo-agent-institution。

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

- Memory Core + Native Edge Graph 提供跨会话的溯源感知推理
- 五个 MCP 服务器：Knowledge Base、Memory Core、GitHub Workflow、Neural Link、File System
- 多租户：接入代码库是配置项而非 fork
- Host Edge 与 Container Cloud 两种独立部署平面

## 适用场景

- 在自己的代码库上运行一个跨模型家族的 AI 维护者团队
- 让多个 agent 共享持久记忆并互相评审
- 通过 GitHub 原生工作流协调 agent 的工程工作

## 场景标签

`Agent 记忆` `多智能体` `编码 Agent` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L100: - **The Brain** — this repository — is the Agent OS: institutional memory, repository knowledge,
> L152: - **A2A + wake substrate** — durable peer coordination across maintainers and harnesses.
> L176: Requirements: **Node.js 24 or newer**, Git, and the service credentials needed by the deployment

## 星数曲线

```mermaid
xychart-beta
    title "neomjs/neo-agent-brain 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-04 15 → 2027-01-02 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0e15ead6a699` · [字段定义](../../DATASET.md)*
