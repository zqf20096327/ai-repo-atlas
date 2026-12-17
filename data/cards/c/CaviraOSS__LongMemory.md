# CaviraOSS/LongMemory

⭐ 4,631 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/CaviraOSS/LongMemory) · [官网](https://cavira.app/projects/longmemory) · 组织维护

**为 LLM 应用与 agent 提供本地持久化记忆引擎**

面向 LLM 应用与自主 agent 的认知记忆引擎，提供 SQLite 本地持久化存储、不可变内容与来源溯源、时间性真值（记录时间与有效时间分离）以及多模式召回（strict/historical/associative/grounded）。以 TypeScript 引擎形式通过 npm 库、CLI、自托管 HTTP 服务、MCP、dashboard 和 VS Code 扩展提供，Python 通过零依赖 HTTP SDK 调用服务。内置项目记忆、Skills、Chat Memory、LLM-Wiki、CodeGraph 等受治理资产，召回受权限、矛盾检测与 token 预算约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite 本地持久化，库模式下无需外部服务或数据库
- 五种召回模式，含时间真值与矛盾门控
- 通过 MCP 接入 Claude Code、Codex、Cursor、Windsurf、n8n、Dify 等工具
- Embeddings 支持经 OpenAI 兼容 API、Gemini、AWS Bedrock、Ollama 等调用

## 适用场景

- 让 AI 编码助手跨会话记住项目决策、架构与历史故障
- 团队共享持久化项目记忆，避免每人重复交代上下文
- 在 n8n/Dify/Flowise 工作流中为 agent 接入可控召回
- 自托管记忆服务替代纯向量检索管道

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: LongMemory is a cognitive memory engine for LLM applications and autonomous agents.
> L174: LongMemory connects to your entire AI stack through **Model Context Protocol (MCP)**, the open standard for agent-
> L22: - One TypeScript engine across npm, CLI, HTTP, MCP, dashboard, and VS Code

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/LongMemory 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 4580 --> 4635
    line [4585, 4584, 4585, 4587, 4589, 4591, 4597, 4601, 4603, 4606, 4610, 4613, 4612, 4614, 4616, 4622, 4625, 4626, 4629, 4630, 4631]
```

2026-11-18 4,585 → 2026-12-17 4,631（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `9df6333bfb56` · [字段定义](../../DATASET.md)*
