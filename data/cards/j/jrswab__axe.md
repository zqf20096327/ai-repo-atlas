# jrswab/axe

⭐ 921 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/jrswab/axe) · [官网](https://docs.getaxe.dev) · 个人维护

**面向开发者的 TOML 定义式单用途 LLM agent CLI 运行器**

Axe 用 Go 编写，以 Unix 工具哲学组织 LLM agent：每个 agent 在 TOML 文件中声明系统提示词、模型选择、skill 文件、上下文文件、工作目录与持久记忆，通过命令行运行并可被子 agent 委托。它定位为执行器而非调度器，可与 cron、git hooks、管道、CI 组合使用；内置文件操作（沙盒限定工作目录）、shell 执行、URL 抓取、web search 工具，支持 MCP 外部工具、token 预算、重试退避与 JSON 输出。提供预编译二进制、go install、源码构建及 Docker 镜像。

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

- TOML 声明式 agent 配置，可版本管理
- 子 agent 委托（深度限制与并行执行）与时间戳 markdown 持久记忆及 LLM 辅助 GC
- stdin 管道输入与 JSON 结构化输出，便于脚本化
- 支持 MCP 工具（SSE / streamable-HTTP）与 token 预算、SSRF 防护

## 适用场景

- 把代码审查、commit message 生成等任务封装成可管道调用的 agent
- 在 git hooks 或 cron 中触发定时/自动化 LLM 任务
- 通过 Docker 加固容器隔离运行 agent，配合本地 Ollama 模型

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A CLI tool for managing and running LLM-powered agents.
> L15: Axe orchestrates LLM-powered agents defined via TOML configuration files. Each agent has its own system prompt, mod
> L17: Axe is the executor, not the scheduler. It is designed to be composed with standard Unix tools — cron, git hooks, p

## 星数曲线

```mermaid
xychart-beta
    title "jrswab/axe 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 912 --> 922
    line [913, 914, 915, 918, 919, 920, 921, 921]
```

2026-11-23 913 → 2026-12-22 921（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `30b4682431e7` · [字段定义](../../DATASET.md)*
