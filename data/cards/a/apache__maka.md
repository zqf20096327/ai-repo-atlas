# apache/maka

⭐ 6,115 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/apache/maka) · [官网](https://maka.apache.org) · 组织维护

**本地优先的 Rust 原生 AI agent 工作台，多端统一运行**

Apache 孵化项目，以单一 Rust Runtime Host 支撑桌面（macOS/Windows/Linux）、终端、iOS 与自托管 Web 等多端前端，后台负责模型执行、权限与 OS 沙箱，所有运行、审批和工具回执记录在追加式 SQLite 日志中。提供个人 agent（Baka）与待办审批队列、共享房间与并行 Git worktree worker、IM 桥接、笔记、插件与技能系统；70+ 内置模型供应商接入，可驱动 Claude Code/Codex 等外部编码 agent。桌面安装包与 npm CLI 均为便捷构建，正式发布为 ASF 签名源码包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust Runtime Host 统一多端，关闭窗口不中断后台运行
- 追加式 SQLite 日志记录每次运行、审批与工具回执
- 70+ 内置模型供应商（含 Anthropic/OpenAI/Ollama 等）与 MCP/ACP 协议支持
- 基于 Seatbelt/bubblewrap/MXC 的 fail-close 命令级 OS 沙箱

## 适用场景

- 在桌面、终端与手机之间切换并接续未完成的 agent 任务
- 把本地工作区接入微信/飞书/Slack 等 IM 通道
- 多 agent 并行 worktree 协作与审批队列管理
- 通过自有服务器 Fleet 控制台管理多台机器

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One Rust Runtime Host and one native UI engine across macOS, Windows, Linux, iOS, Terminal, and self-hosted Web ,
> L20: Most agent tools are either a thin chat box wrapped in Electron or a headless CLI that loses state the moment a ter
> L45: - **70+ Built-in Model Providers**: Anthropic, OpenAI, Google Gemini, DeepSeek, Kimi, MiniMax, Qwen, GLM, Groq, Ope

## 星数曲线

```mermaid
xychart-beta
    title "apache/maka 星数(近 24 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 5986 --> 6126
    line [5997, 6000, 6005, 6011, 6014, 6017, 6021, 6026, 6031, 6030, 6028, 6027, 6029, 6033, 6032, 6035, 6036, 6039, 6041, 6043, 6048, 6060, 6092, 6115]
```

2026-11-23 5,997 → 2026-12-22 6,115（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d89b704da7ca` · [字段定义](../../DATASET.md)*
