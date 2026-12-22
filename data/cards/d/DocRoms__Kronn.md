# DocRoms/Kronn

⭐ 23 · Rust · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/DocRoms/Kronn) · 个人维护 · 中文 README

**自托管控制台：统一管理多编码 agent 与工作流**

自托管的 agentic 工程平台：从一个仪表盘运行 Claude Code、Codex、Gemini CLI 等 CLI agent、Ollama 本地模型与 LiteLLM/NVIDIA/OpenRouter 等 HTTP 提供方，共享 MCP、加密密钥库与项目上下文。核心机制包括多 agent 房间与基于 git worktree 的任务编排、15 种步骤类型的工作流引擎（含零 token 的 ApiCall/Exec/Gate）、生成 docs/ 树的仓库审计与反幻觉守卫、以及用影子运行对比不同 agent/模型/提示词版本的步骤测试。AGPL-3.0，pre-1.0，minor 版本间可能有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个界面管理 11 种 agent 类型：7 种 CLI agent、Ollama、LiteLLM、NVIDIA 及任意 OpenAI 兼容端点
- 多 agent 房间编排：worker 各自 git worktree，按 Definition of Done 审查后合并为单个 PR
- 步骤影子机制：同输入并行运行另一版本，比较 token/成本/输出后一键升级
- 仓库审计生成 docs/ 树作为所有 agent 的项目上下文，并标记虚构的文件与行号

## 适用场景

- 在本地或混合云环境下统一运行和管理多个编码 agent
- 把重复任务固化成确定性与 agent 步骤混合的工作流
- 为仓库生成供 agent 读取的结构化 AI 文档
- 在多个仓库、多台机器间跨项目共享一次 agent 讨论

## 场景标签

`模型网关` `多智能体` `工作流自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Kronn is a self-hosted agentic engineering platform. Deterministic workflows handle repeatable tasks. You decide 
> L18: Run your coding agents (Claude Code, Codex, Gemini CLI, OpenCode…), local models with Ollama and HTTP providers suc
> L117: **Prerequisite:** at least one local CLI agent, Ollama, or an existing LiteLLM proxy. Kronn drives the runtime you

## 星数曲线

```mermaid
xychart-beta
    title "DocRoms/Kronn 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-09", "2026-12-12", "2026-12-22"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-23 20 → 2026-12-22 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9851d60b448a` · [字段定义](../../DATASET.md)*
