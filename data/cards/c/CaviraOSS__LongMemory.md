# CaviraOSS/LongMemory

⭐ 4,654 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/CaviraOSS/LongMemory) · [官网](https://cavira.app/projects/longmemory) · 组织维护

**为 LLM 应用与 agent 提供本地持久化记忆的引擎**

以 TypeScript 实现的认知记忆引擎，为 LLM 应用和自主 agent 提供持久存储：SQLite 本地存储、时间真值（记录时间/有效时间分离）、不可变内容与来源追踪、五种召回模式（严格/历史/联想/依据/多语言）、生命周期衰减与压缩，以及按项目/租户/用户/角色的治理范围控制。通过 npm 库、CLI、自托管 HTTP 服务、MCP、dashboard 和 VS Code 扩展多形态交付，并提供面向 Claude Code、Codex、Cursor、n8n、Dify 等宿主的集成目录。嵌入通过 OpenAI 兼容 API、Gemini、Ollama 等外部服务获取。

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

- SQLite 本地优先存储，内容/向量/哈希/来源不可变
- 五种召回模式含时间真值与矛盾、权限、token 预算门控
- MCP 协议接入 Claude Code、Codex、Cursor、Windsurf 等宿主
- npm 库、CLI、HTTP 服务、Docker、VS Code 扩展多形态交付

## 适用场景

- 让 AI 编码助手跨会话记住项目决策、架构与历史缺陷
- 团队共享项目记忆空间，避免向每个新会话重复解释上下文
- 用 n8n/Dify/Flowise 构建带持久记忆的自动化工作流
- 需要审计决策来源与时间演变链的知识管理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: LongMemory is a cognitive memory engine for LLM applications and autonomous agents.
> L28: - One TypeScript engine across npm, CLI, HTTP, MCP, dashboard, and VS Code
> L174: - **Embeddings** through OpenAI-compatible APIs, Gemini, AWS Bedrock, Ollama, Siray, AssetFeed, and local HTTP mod
> L180: LongMemory connects to your entire AI stack through **Model Context Protocol (MCP)**, the open standard for agent-

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/LongMemory 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4577 --> 4661
    line [4584, 4585, 4587, 4589, 4591, 4597, 4601, 4603, 4606, 4610, 4613, 4612, 4614, 4616, 4622, 4625, 4626, 4629, 4630, 4631, 4634, 4640, 4645, 4647, 4652, 4654]
```

2026-11-24 4,584 → 2026-12-23 4,654（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `fab014840865` · [字段定义](../../DATASET.md)*
