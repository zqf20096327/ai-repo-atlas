# Balanov/uncut

⭐ 105 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Balanov/uncut) · [官网](https://balanov.pro/uncut/) · 个人维护

**面向 shell/CI 的无头编码 agent 运行壳：不截断上下文**

用 Go 编写的编码 agent 运行壳，以单个 7 MB 静态二进制分发，无运行时依赖。提供 read/write/replace/run_command 四个工具与 agent 循环，通过 stdin/stdout 与 JSONL 会话工作；每次模型调用发送完整对话历史，不截断、不摘要，provider 截断时以退出码显式报错。接入任意 OpenAI 兼容端点，含本地模型。无 TUI、遥测、插件系统与自动重试。作者声明其非沙盒，模型可执行任意 shell 命令。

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

- 单静态二进制，无运行时依赖，Linux/macOS/Windows amd64+arm64
- 每次调用发送完整历史，provider 截断时显式报错（exit 3）
- append-only JSONL 会话可完整回放与恢复
- 兼容任意 OpenAI 端点，含本地 Ollama 服务器

## 适用场景

- 在 shell 管道中对 diff/日志运行 agent 分析
- 在 CI 任务或容器中运行无头编码 agent
- 用本地模型做 agent 实验且要求可复现的完整传输

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L31: UNCUT is a tiny coding-agent harness for shell pipelines, CI jobs, containers, and agent experiments. It deliberate
> L40: - **Provider neutral.** Works with OpenAI-compatible Chat Completions endpoints, including local servers.
> L228: **UNCUT is not a sandbox.** The model can execute shell commands with your operating-system user's permissions. Wo

## 星数曲线

```mermaid
xychart-beta
    title "Balanov/uncut 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-24"]
    y-axis "stars" 100 --> 106
    line [103, 105, 104, 102, 101, 102, 103, 105, 105]
```

2026-11-25 103 → 2026-12-24 105（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7df5d2f7a84c` · [字段定义](../../DATASET.md)*
