# tidert/tidert

⭐ 12 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/tidert/tidert) · [官网](https://tidert.com) · 组织维护

**团队自托管的多 agent 运行时：含模型网关与仪表盘**

以单个 Go 运行时交付 agent 后端：提供会话 API 与流式事件、持久会话、终端用户认证（OAuth token 交换）、MCP 工具接入、人工审批、配额计费、知识库与渠道（WhatsApp/Telegram）。agent 以 app.yaml 清单声明，存于 Git 审查部署。敏感操作在 bubblewrap 沙箱执行；网关仪表盘按会话展示追踪与成本，支持把历史会话冻结为数据集做回归回放。运行环境为带 cgroups v2 的 Linux，配 SQLite 或 Postgres；FSL-1.1-ALv2 许可，生产环境无需 license key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agents、API、持久会话、MCP 工具、审批、RAG、渠道集成于单一 Go 运行时
- 模型网关按客户/agent/会话追踪配额、token 与成本，仪表盘展示逐步追踪
- 历史会话冻结为数据集，在新版本/模型/prompt 上回放对比
- 模型中立：Anthropic、OpenAI、Ollama 或任何 OpenAI 兼容 provider

## 适用场景

- 给自己的产品接入 agent 后端而无需自建框架层
- SaaS 按客户回算 LLM 用量与成本
- 在真实历史会话上验证运行时或 prompt 变更的影响
- 通过审批流程约束 agent 的敏感操作

## 场景标签

`模型网关` `多智能体` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L15: Everything a team builds today around a framework like LangGraph, delivered as one Go runtime on a plain Linux VM: 
> L74: **A finished backend, not a framework.** A framework gives you a loop. TideRT gives you the server, end-user auth, 
> L88: **Model-neutral.** Anthropic, OpenAI, Ollama or any OpenAI-compatible provider. Standard protocols: MCP for tools.

## 星数曲线

```mermaid
xychart-beta
    title "tidert/tidert 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 13
    line [4, 3, 7, 8, 10, 11, 12, 12]
```

2026-12-16 4 → 2027-01-02 12（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `1ff2f71e9937` · [字段定义](../../DATASET.md)*
