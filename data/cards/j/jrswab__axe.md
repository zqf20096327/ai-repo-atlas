# jrswab/axe

⭐ 915 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/jrswab/axe) · [官网](https://docs.getaxe.dev) · 个人维护

**用 TOML 定义并在 CLI 运行单一用途 AI agent 的工具**

以二进制形式运行由 TOML 文件定义的 LLM agent，每个 agent 有独立的系统提示、模型选择、技能文件、工作目录与持久记忆，可通过 LLM tool use 委派子 agent。不自带调度器，设计为与 cron、git hooks、管道等 Unix 工具组合使用；支持 stdin 输入、JSON 结构化输出、token 预算、MCP 外部工具接入。安装提供预编译二进制（Linux/macOS/Windows）、go install 与源码构建，需 Go 1.26.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TOML 声明式 agent 配置，可版本控制
- 多 provider 支持：Anthropic、OpenAI、Ollama、OpenCode、AWS Bedrock
- 子 agent 委派与持久记忆（带 LLM 辅助的 GC）
- 支持 MCP 工具、stdin 管道与 token 预算

## 适用场景

- 在 git hooks 或 cron 中触发代码审查/提交信息生成等单一任务 agent
- 用管道把 git diff、日志文件直接喂给 agent 处理
- 将多个小型 agent 组合成处理链
- 在 Docker 隔离容器中运行 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A CLI tool for managing and running LLM-powered agents.
> L15: Axe orchestrates LLM-powered agents defined via TOML configuration files. Each agent has its own system prompt, mod
> L17: Axe is the executor, not the scheduler. It is designed to be composed with standard Unix tools — cron, git hooks, p

## 星数曲线

```mermaid
xychart-beta
    title "jrswab/axe 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-18", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-05"]
    y-axis "stars" 897 --> 916
    line [910, 898, 909, 910, 911, 912, 913, 914, 915, 915]
```

2026-11-02 910 → 2026-12-05 915（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `087a43df9ee2` · [字段定义](../../DATASET.md)*
