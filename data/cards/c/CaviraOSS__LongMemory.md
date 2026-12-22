# CaviraOSS/LongMemory

⭐ 4,652 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/CaviraOSS/LongMemory) · [官网](https://cavira.app/projects/longmemory) · 组织维护

**面向 LLM 应用与 agent 的本地持久记忆引擎**

为 LLM 应用与自主 agent 提供本地优先的持久记忆存储：SQLite 保存不可变内容、溯源与时间真值，支持严格/历史/联想/接地/多语言五种召回模式，带治理（租户/用户/角色/agent 范围）与生命周期（衰减、强化、压缩）。通过 npm 库、CLI、自托管 HTTP 服务、MCP、dashboard 与 VS Code 扩展多种形态提供；本地内嵌使用无需服务或外部数据库。README 未给出许可证文本之外的版本定价信息。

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

- SQLite 本地优先存储，内容不可变并带溯源与时间真值
- 五种召回模式与 token 预算约束的证据选择
- 通过 MCP 接入 Claude Code、Codex、Gemini CLI、Copilot、Cursor 等主机
- npm 库 / CLI / HTTP 服务 / MCP / dashboard / VS Code 多形态

## 适用场景

- 让 AI 编码助手跨会话记住项目决策与代码事实
- 为 agent 工作流提供带治理与审计的项目记忆
- 自托管团队共享记忆服务器，多工具一致访问

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: LongMemory is a cognitive memory engine for LLM applications and autonomous agents.
> L28: - One TypeScript engine across npm, CLI, HTTP, MCP, dashboard, and VS Code
> L174: - **Embeddings** through OpenAI-compatible APIs, Gemini, AWS Bedrock, Ollama, Siray, and local HTTP models.

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/LongMemory 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 4578 --> 4658
    line [4584, 4585, 4587, 4589, 4591, 4597, 4601, 4603, 4606, 4610, 4613, 4612, 4614, 4616, 4622, 4625, 4626, 4629, 4630, 4631, 4634, 4640, 4645, 4647, 4652]
```

2026-11-23 4,584 → 2026-12-22 4,652（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `959679ed83e4` · [字段定义](../../DATASET.md)*
