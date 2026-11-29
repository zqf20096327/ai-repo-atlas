# aantich/oneringai

⭐ 74 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/aantich/oneringai) · [官网](https://oneringai.io) · 个人维护

**TypeScript agent 库：统一接入多模型构建智能体**

OneRingAI 是一个 TypeScript 库，用于构建 agents、认证工具连接、长期记忆与多模态 AI。核心机制：自有 agent loop 可切换多个模型 provider；通过 AgentRuntime 把同一 agent 定义绑定到 OneRingAI、本地 Codex/Claude SDK 或托管 OpenAI/Claude agent 等不同 harness；Named connector 统一管理凭证与 OAuth；MemorySystem 以实体和溯源事实表示知识，支持图/向量检索与权限控制；工具可来自应用函数、插件、connector 或 MCP server。支持浏览器与 Node.js 同一 API。需 Node.js 22.13+ 或 24+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 agent 定义可绑定到 OneRingAI、本地 Codex/Claude SDK 或托管 OpenAI/Claude agent harness
- Named connector 统一凭证管理，50 种认证模板，支持 OAuth 刷新与加密存储
- MemorySystem 提供实体/事实建模、语义检索、图遍历与权限隔离
- 支持 Ollama 与 oMLX 在 Apple silicon 上运行本地模型

## 适用场景

- 在应用中构建可切换模型 provider 的 agent
- 为 agent 接入 GitHub/Slack/Google Workspace 等外部服务的认证工具
- 为多用户应用构建带权限控制的长期记忆系统
- 在浏览器和 Node.js 中运行同一套 agent 代码

## 场景标签

`Agent 框架` `Agent 记忆` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L5: OneRingAI is a TypeScript library for agents, authenticated tools, long-term
> L63: |**Interchangeable agent harnesses**|Define instructions and selected application tools once; bind OneRingAI, local
> L231: `AgentRuntime` separates a logical definition from its execution binding.

## 星数曲线

```mermaid
xychart-beta
    title "aantich/oneringai 星数(近 3 点)"
    x-axis ["2026-10-27", "2026-11-26", "2026-11-29"]
    y-axis "stars" 72 --> 75
    line [73, 74, 74]
```

2026-10-27 73 → 2026-11-29 74（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d79ec9dc5aeb` · [字段定义](../../DATASET.md)*
