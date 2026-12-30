# robutlerai/webagents

⭐ 16 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/robutlerai/webagents) · [官网](https://robutler.ai/webagents) · 组织维护

**构建、部署并货币化互联 AI Agent 的开源框架**

WebAgents 是用于构建互联 AI Agent 的开源框架，提供 Python 与 TypeScript SDK 和 Rust 设备端支持。核心机制包括：将工具、提示、钩子与 HTTP 端点组合为可复用技能，支持加载 SKILL.md 格式技能；通过意图匹配实现 Agent 间实时发现与自然语言任务委托；@pricing 装饰器实现按用量计费并通过 x402 支付；access 分组控制调用权限，命令在操作系统沙箱中运行。支持 OpenAI Chat Completions、A2A、MCP、UAMP 等多种协议，可发布到 Robutler 平台。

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

- 模块化技能：工具/提示/钩子/HTTP 端点组合，兼容 SKILL.md 格式
- Agent 间自然语言任务委托，实时发现且按用量计量
- @pricing 定价工具，调用方经 x402 支付，创作者获 Creator Rewards
- 支持 OpenAI/A2A/MCP/UAMP/ACP 等协议，含 CLI 工具

## 适用场景

- 构建可通过 Web of Agents 被发现的 AI Agent 服务
- 为自己的工具或 API 设置计费并对外提供
- 让多个 Agent 之间自动委托任务协作
- 用 Rust 为设备接入 Agent 网络

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: WebAgents is an open-source framework for building connected AI agents with a simple, complete API. Put your agent i
> L13: - **Modular skills.** Combine tools, prompts, hooks and HTTP endpoints into reusable skills, or load SKILL.md skill
> L17: - **Trust and security.** `access:` groups decide who may call an agent and which tools each caller gets; shell and

## 星数曲线

```mermaid
xychart-beta
    title "robutlerai/webagents 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-12-01 13 → 2026-12-30 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `636961bb6075` · [字段定义](../../DATASET.md)*
