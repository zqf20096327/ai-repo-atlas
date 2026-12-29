# querymt/querymt

⭐ 15 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/querymt/querymt) · [官网](https://query.mt) · 组织维护

**开发者可配置文件的编码 agent 工作区，接云端或本地模型**

QueryMT 是一个开源的编码 agent 工作区：通过配置文件定义 agent，让 agent 读代码、运行测试、生成 diff 并等待用户接受变更。可在同一会话切换云端与本地模型，也可为同一任务的不同 agent 分配不同模型。提供 Desktop 应用与 qmtcode/qmt/qmacp/qmcp 等命令行工具，支持 TOML 配置复用、多机共享模型（Mesh）、MCP 工具与 ACP 协议，附带 Rust 库与 Python 接入示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 配置驱动的 agent 定义：TOML 保存模型、工具与指令
- 本地（Ollama/llama.cpp）与云端模型可在同一会话切换
- Coder Team 多 agent 协作：explorer/coder/reviewer 分工与 Git worktree
- QueryMT Mesh 在多台机器间共享模型 provider

## 适用场景

- 让 agent 追踪 bug、运行测试并审查代码变更
- 编码 agent 与审查 agent 使用不同模型协作
- 在笔记本上调用工作站的 GPU 模型
- 用脚本通过 ACP 驱动多个 agent 工作流

## 场景标签

`编码 Agent` `Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: QueryMT is an open-source workspace for coding agents. Ask an agent to trace a bug,
> L26: You can use Codex, Claude Code (Anthropic), xAI or Kimi Code, add an API key
> L48: **Reuse your setup.** Save the model, tools and instructions for a task in

## 星数曲线

```mermaid
xychart-beta
    title "querymt/querymt 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-25", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-30 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `990caf81ebdd` · [字段定义](../../DATASET.md)*
