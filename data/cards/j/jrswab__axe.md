# jrswab/axe

⭐ 919 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/jrswab/axe) · [官网](https://docs.getaxe.dev) · 个人维护

**给开发者的单用途 LLM agent 命令行执行器**

以 Go 编写的 CLI 工具，用 TOML 文件声明式定义 LLM agent，每个 agent 有独立的系统提示词、模型选择、技能文件、上下文、工作目录与持久记忆，可委托子 agent。定位为执行器而非调度器，通过与 cron、git hooks、管道等 Unix 工具组合触发运行；支持 stdin 管道输入、JSON 输出、token 预算、MCP 工具接入与 Docker 隔离运行。需 Go 1.26.11+ 源码构建或使用预编译二进制。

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

- TOML 声明式 agent 配置，支持子 agent 委托（深度限制与并行执行）
- 多提供商支持：Anthropic、OpenAI、Ollama、OpenCode、AWS Bedrock
- stdin 管道输入与 JSON 结构化输出，便于脚本化组合
- 持久记忆与 LLM 辅助的记忆垃圾回收（axe gc）

## 适用场景

- 用 git hooks 触发 agent 做提交前代码审查
- 把 git diff 或日志通过管道喂给 agent 分析
- 用 cron 定时运行单用途 agent 处理重复任务
- 在 Docker 容器中隔离运行本地或云端模型的 agent

## 场景标签

`代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A CLI tool for managing and running LLM-powered agents.
> L15: Axe orchestrates LLM-powered agents defined via TOML configuration files. Each agent has its own system prompt, mod
> L17: Axe is the executor, not the scheduler. It is designed to be composed with standard Unix tools — cron, git hooks, p

## 星数曲线

```mermaid
xychart-beta
    title "jrswab/axe 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 911 --> 920
    line [912, 913, 914, 915, 918, 919, 919]
```

2026-11-18 912 → 2026-12-17 919（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ffa56c57f6a1` · [字段定义](../../DATASET.md)*
