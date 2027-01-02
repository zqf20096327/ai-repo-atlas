# jrswab/axe

⭐ 926 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/jrswab/axe) · [官网](https://docs.getaxe.dev) · 个人维护

**面向开发者的单用途 LLM agent 命令行运行器**

用 Go 编写的 CLI 工具，用于管理并运行由 TOML 文件定义的 LLM agent：每个 agent 拥有独立的 system prompt、模型选择、技能文件、上下文、工作目录与持久化记忆，并可通过 LLM tool use 委派子 agent。axe 定位为执行器而非调度器，可与 cron、git hooks、管道、CI 等 Unix 工具组合使用。安装方式包括 GitHub 预编译二进制、go install 与源码构建（需 Go 1.26.11+），亦提供 Docker 镜像与 docker-compose（含 Ollama sidecar 配置）。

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

- TOML 声明式定义 agent，支持版本控制
- 多 provider 支持：Anthropic、OpenAI、Ollama、OpenCode、AWS Bedrock
- 子 agent 委派（深度限制与并行执行）与带时间戳的持久记忆
- 内置文件操作、shell 执行、URL 抓取、web 搜索工具，支持 MCP 服务器接入

## 适用场景

- 在 git hooks 中自动生成 commit message 或做代码审查
- 通过管道把 git diff、日志文件喂给 agent 分析
- 用 cron 定时触发单用途自动化任务
- 在隔离容器中安全运行 agent

## 场景标签

`Agent 框架` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: A CLI tool for managing and running LLM-powered agents.
> L11: Axe treats LLM agents the same way Unix treats programs. Each agent does one thing well. You define it in a TOML fi
> L15: Axe orchestrates LLM-powered agents defined via TOML configuration files. Each agent has its own system prompt, mod
> L17: Axe is the executor, not the scheduler. It is designed to be composed with standard Unix tools — cron, git hooks, p

## 星数曲线

```mermaid
xychart-beta
    title "jrswab/axe 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 914 --> 927
    line [915, 918, 919, 920, 921, 923, 924, 925, 926, 926]
```

2026-12-04 915 → 2027-01-02 926（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2d1ca4c6fb16` · [字段定义](../../DATASET.md)*
