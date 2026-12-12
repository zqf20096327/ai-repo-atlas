# jrswab/axe

⭐ 919 · Go · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/jrswab/axe) · [官网](https://docs.getaxe.dev) · 个人维护

**用 TOML 定义并从命令行运行单一职责 LLM agent 的 CLI 工具**

Axe 是一个运行 LLM agent 的 Go 编写的 CLI 执行器：每个 agent 在 TOML 文件中声明系统提示、模型选择、技能文件、上下文、工作目录、持久记忆与子 agent 委托，通过终端、管道、git hooks、cron 或 CI 触发。定位为执行器而非调度器，可与 cron、git hooks、管道等 Unix 工具组合。支持 stdin 管道输入、JSON 结构化输出、token 预算、MCP 外部工具、重试与 dry-run。提供预编译二进制、go install、源码构建与 Docker 镜像（含 compose 与 Ollama sidecar）。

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

- TOML 声明式定义 agent，含持久记忆与记忆 GC（`axe gc`）
- 子 agent 委托（带深度限制与并行执行）与 stdin 管道输入
- 多 provider：Anthropic、OpenAI、Ollama（本地模型）、OpenCode、AWS Bedrock
- Docker 容器加固运行：非 root、只读根文件系统、SSRF 输出白名单

## 适用场景

- 在 git hook 或 CI 中对 git diff 自动执行代码审查
- 把日志或错误输出通过管道交给专职 agent 分析
- 用 cron 定时触发带持久记忆的单用途 agent 任务

## 场景标签

`代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A CLI tool for managing and running LLM-powered agents.
> L15: Axe orchestrates LLM-powered agents defined via TOML configuration files. Each agent has its own system prompt, mod
> L17: Axe is the executor, not the scheduler. It is designed to be composed with standard Unix tools — cron, git hooks, p

## 星数曲线

```mermaid
xychart-beta
    title "jrswab/axe 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-18", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-12"]
    y-axis "stars" 909 --> 920
    line [910, 911, 912, 913, 914, 915, 918, 919]
```

2026-11-13 910 → 2026-12-12 919（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `6033bc1d66e0` · [字段定义](../../DATASET.md)*
