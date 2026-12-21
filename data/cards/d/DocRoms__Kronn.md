# DocRoms/Kronn

⭐ 23 · Rust · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/DocRoms/Kronn) · 个人维护

**自托管控制台：统一管理多个 AI 编码代理与工作流**

自托管的面板式控制平面，用于运行和管理编码代理：一个仪表盘接入七种 CLI 代理（Claude Code、Codex、OpenCode、Gemini CLI 等）与 Ollama、LiteLLM、NVIDIA、OpenRouter 等 HTTP 提供商。核心机制包括：所有代理共享同一套 MCP 与加密密钥库、多代理房间与编排器（git worktree 分道、按 Definition of Done 审查、合并为单个 PR）、15 种步骤类型的工作流引擎、含步骤影子对比的版本测试，以及生成供代理读取的 docs/ 树的仓库审计与反幻觉检查。AGPL-3.0 许可，0.15.3 处于 pre-1.0 阶段。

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

- 一个面板接入 11 种代理类型（7 种 CLI + Ollama/LiteLLM/NVIDIA/OpenAI 兼容端点）
- 多代理房间与编排器：worktree 分道执行、DoD 审查、单 PR 集成
- 步骤影子机制：同输入并行重跑对比输出、token、成本与确定性
- 仓库审计生成 docs/ 树作为代理上下文，含反幻觉守卫

## 适用场景

- 用一个仪表盘统一管理和切换多个编码代理与本地模型
- 把多步 PR 审查等重复流程固化成可复用工作流
- 在纯本地（Ollama + ComfyUI）环境下私有运行代理
- 用影子运行在上线前对比不同模型或提示版本的表现

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: **Run your coding agents (Claude Code, Codex, Gemini CLI, OpenCode…), local models with Ollama and HTTP providers s
> L109: **Prerequisite:** at least one local CLI agent, Ollama, or an existing LiteLLM proxy. Kronn drives the runtime you

## 星数曲线

```mermaid
xychart-beta
    title "DocRoms/Kronn 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-09", "2026-12-12", "2026-12-21"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-22 20 → 2026-12-21 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2ce7b70be6b0` · [字段定义](../../DATASET.md)*
