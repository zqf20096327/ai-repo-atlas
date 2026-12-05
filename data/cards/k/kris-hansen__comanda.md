# kris-hansen/comanda

⭐ 335 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/kris-hansen/comanda) · [官网](https://comanda.sh) · 个人维护

**终端内编排多个编码 Agent 的 YAML 工作流运行时**

面向终端的 Agent 工作流运行时：用英文描述目标后生成可检视、可版本化的 YAML 工作流，在同一流程中调度 Claude Code、Gemini CLI、OpenAI Codex、Kimi Code、API 模型及本地模型。核心机制包括带状态持久化与检查点续跑的 agentic loop、可配置的质量门（测试/lint/安全检查）、Git worktree 并行实现、代码库索引与知识图谱、SQLite FTS5 语义记忆、MCP 服务暴露。通过 brew/go install/预编译二进制安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从自然语言生成可检视、可版本化的 YAML 工作流
- agentic loop 支持状态持久化、检查点恢复与质量门
- 编排 Claude Code/Gemini CLI/Codex/Kimi Code/本地模型
- 代码库索引转知识图谱，附 localhost 可视化

## 适用场景

- 让编码 Agent 迭代实现功能直至测试与安全检查通过
- 多个 Agent 并行评审 git diff
- 把工作流暴露为 MCP 工具或 HTTP 端点在 CI 中运行
- 构建并可视化代码库知识图谱辅助 Agent 回忆上下文

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: > Comanda is the terminal-native runtime for durable, self-improving agent work in a repository. Describe a workflow
> L52: Coordinate Claude Code, Gemini CLI, OpenAI Codex, Kimi Code, API models, and local models in one workflow. Give age
> L109: Comanda sits between a coding agent and an agent framework: it turns agent work into a durable, reviewable program

## 星数曲线

```mermaid
xychart-beta
    title "kris-hansen/comanda 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-21", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 328 --> 336
    line [332, 329, 332, 333, 334, 333, 334, 335, 335]
```

2026-11-02 332 → 2026-12-05 335（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `680084939331` · [字段定义](../../DATASET.md)*
