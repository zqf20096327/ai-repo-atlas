# HWYD/ai-mind

⭐ 19 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/HWYD/ai-mind) · 个人维护 · 中文 README

**面向开发者的 AI Runtime 骨架：验证聊天应用的分层与受控执行**

以可运行 Web 应用形式呈现的 AI Native Runtime Skeleton，从本地聊天闭环逐步演进到结构化流式协议、Tool Calling、Skill Runtime、MCP 集成与受控 Agent。核心机制包括 NDJSON 流协议（stream-core）、Capability Model 统一描述 Tool/Resource/Prompt、Provider Registry 隔离模型差异、Redis 限流与 PostgreSQL 记忆持久化。README 明确其非完整商业化 Agent 平台，不开放任意副作用 Tool 与用户自定义编排，生产部署待验收。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 结构化 NDJSON 流式协议承载文本、Tool Trace、Agent 过程与 Artifact
- Capability Model 统一描述 Tool/Resource/Prompt，支持 local stdio 与 remote Streamable HTTP MCP
- 受控 Agent 设计：明确入口、白名单能力、有限步骤与可观察过程
- pnpm + Turborepo workspace，提供 Electron Desktop Host（Windows x64 / macOS arm64）

## 适用场景

- 探索 AI 应用聊天框背后的 Runtime 分层与流式协议设计
- 参考 MCP Tool/Resource/Prompt 的最小接入闭环
- 作为受控 Agent（白名单能力、有限预算）的工程样例
- 研究 AI 应用前端的可观察流式交互实现

## 场景标签

`Agent 框架` `模型网关` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: AI Mind 是一个持续演进的 **AI Native Runtime Skeleton**。它通过一个可运行的 Web 应用，验证 AI 应用从单轮聊天走向能力接入、结构化流式协议、Skill Runtime、MCP 集成与受控
> L76: - Model Catalog 用稳定 modelId 完成白名单选择，Provider Registry 隔离 Ollama、Qwen 与 DeepSeek 的差异。

## 星数曲线

```mermaid
xychart-beta
    title "HWYD/ai-mind 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-23"]
    y-axis "stars" 18 --> 21
    line [20, 19, 19]
```

2026-11-24 20 → 2026-12-23 19（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `646d7568cc09` · [字段定义](../../DATASET.md)*
