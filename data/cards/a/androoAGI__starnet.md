# androoAGI/starnet

⭐ 2,127 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/androoAGI/starnet) · [官网](https://github.com/androoAGI/starnet-releases/releases/latest) · 个人维护

**像素风桌面 AI agent 基地：本地运行真实模型与工具的 agent 编排站**

StarNet 是本地优先的桌面 agent harness（Tauri/Rust 外壳 + Node sidecar 运行时）：创建带职业、人格与权限的多个 agent，编入像素风空间站，各自拥有独立工作区、记忆与受限权限并发执行真实模型调用与工具操作；房间布局即工作流。密钥存于 OS keychain，模型经 OpenRouter key 或 Anthropic/OpenAI/Google 账号接入，也可配 Ollama 本地模型免费运行。支持 Telegram/Discord/Slack 等远程对话、cron 定时任务、MCP 连接器、语音输入与 `starnet` 终端命令行。当前为早期发布，Windows 覆盖最充分，Linux 非公开支持目标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 agent 并发运行，各自独立工作区、记忆与受限权限
- BYOK 接入 OpenRouter/Anthropic/OpenAI/Google，或 Ollama 本地模型
- MCP 连接器、多聊天渠道接入、cron 调度与 Night Shift 无人值守
- 终端命令行 starnet：仪表盘、审批、事件流与单次任务运行

## 适用场景

- 在本地桌面编排多个 AI agent 并发执行真实任务
- 用 Ollama 本地模型零成本体验多 agent 工作流
- 通过 Telegram/Discord 等渠道远程指挥 agent 干活
- 从 OpenClaw/Hermes 导入已有 agent 配置继续使用

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L18: StarNet is a local-first desktop harness where you create AI agents, organize them into a
> L47: - Model calls stream through the local Node sidecar.
> L155: |`sidecar/`|Local Node agent runtime: providers, tools, persistence, budgets, consent.|

## 星数曲线

```mermaid
xychart-beta
    title "androoAGI/starnet 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1915 --> 2146
    line [1934, 1945, 1952, 1964, 1971, 1983, 1988, 1994, 2002, 2015, 2026, 2034, 2043, 2050, 2055, 2061, 2063, 2075, 2080, 2092, 2098, 2100, 2105, 2111, 2116, 2125, 2127]
```

2026-11-26 1,934 → 2026-12-25 2,127（+193）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `93e5726bfa32` · [字段定义](../../DATASET.md)*
