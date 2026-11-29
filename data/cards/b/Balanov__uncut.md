# Balanov/uncut

⭐ 104 · Go · MIT · 推送 2026-11-28 · [GitHub](https://github.com/Balanov/uncut) · [官网](https://balanov.pro/uncut/) · 个人维护

**面向 shell/CI 的无头 coding agent 运行外壳：不截断上下文**

UNCUT 是一个以 Go 编写的 coding-agent 运行外壳（harness），面向 shell 管道、CI 任务、容器与 agent 实验。它无 TUI、无遥测、无自动重试与上下文压缩：每次模型调用发送完整对话，文件内容与命令输出不被截断，provider 截断时以退出码 3 显式失败而非当作成功。提供四个文件/命令工具、可选 JSONL 会话续跑、NDJSON 事件输出，接入 OpenAI 兼容 Chat Completions 端点（含本地服务器）。单文件静态二进制分发，支持 Linux/macOS/Windows 的 amd64/arm64，MIT 许可。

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

- 单静态二进制（约 7 MB），837 行实现，无第三方 Go 依赖
- provider 截断时显式报错（exit 3），不静默截断或压缩上下文
- append-only JSONL 会话，失败步骤不写入，可完整续跑
- OpenAI 兼容端点接入，本地端点默认无需 API key

## 适用场景

- 在 CI 或容器里以管道方式运行 coding agent 任务
- 用本地 Ollama 模型做 agent 行为实验
- 审查 diff 或日志并让 agent 修复失败的测试
- 需要完整会话记录可复现的 agent 运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: UNCUT is a tiny coding-agent harness for shell pipelines, CI jobs, containers, and agent experiments. It deliberate
> L29: - **Provider neutral.** Works with OpenAI-compatible Chat Completions endpoints, including local servers.
> L31: - **Forkable.** 837 lines of implementation Go, four tools, one provider protocol, one agent loop, MIT license.

## 星数曲线

```mermaid
xychart-beta
    title "Balanov/uncut 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29"]
    y-axis "stars" 3 --> 294
    line [27, 257, 263, 265, 266, 267, 270, 105, 101, 102, 103, 105, 104]
```

2026-11-02 27 → 2026-11-29 104（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d917f0d02014` · [字段定义](../../DATASET.md)*
