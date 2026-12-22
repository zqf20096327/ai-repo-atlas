# awizemann/scarf

⭐ 949 · Swift · MIT · 推送 2026-12-21 · [GitHub](https://github.com/awizemann/scarf) · [官网](https://awizemann.github.io/scarf/) · 个人维护 · 中文 README

**给 Hermes AI agent 用的原生 macOS/iOS 管理客户端**

以 Swift 6/SwiftUI 编写的原生客户端，为 Hermes 终端 agent 提供图形界面：会话与对话历史浏览、富流式 Chat（ACP）或真实终端交互、项目看板与仪表盘、memory/skills 编辑、cron 与 MCP 服务器管理、token 用量与成本统计。支持多窗口多服务器：本地 ~/.hermes/ 自动发现，远程主机走系统 SSH（复用 ~/.ssh/config），无中间服务；按所连 Hermes 版本做能力门控（v0.6–v1.0.8）。iOS 伴侣应用 ScarfGo 上架 App Store，SSH 密钥在设备端生成并存于 Keychain。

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

- 多窗口多服务器管理：本地 + SSH 远程主机，无中间服务
- Rich Chat（ACP 流式）与 SwiftTerm 真实终端双模式
- memory/skills/cron/MCP/config.yaml 的 GUI 化编辑，Hermes 状态只读打开、写操作经 hermes CLI
- 模型选择面板支持本地模型发现（Ollama、LM Studio、vLLM、llama.cpp）

## 适用场景

- 在 Mac 上以图形界面查看和管理多台机器上的 Hermes agent 会话与配置
- 用 iPhone 通过 SSH 随时查看 agent 项目状态并进行对话
- 为 agent 配置消息平台（Telegram/Discord/Slack 等）和 cron 任务

## 场景标签

 · 领域:AI agent 工具/桌面客户端

## 证据(README 行号)

> L5:  The native Mac &amp; iOS app for your Hermes AI agent.
> L37: - **Full control.** Chat with rich streaming (ACP) or a real terminal, edit memory and skills, manage cron, gateway
> L117: Scarf is a multi-window app — each window binds to one Hermes server. Your local `~/.hermes/` appears automaticall

## 星数曲线

```mermaid
xychart-beta
    title "awizemann/scarf 星数(近 16 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 921 --> 951
    line [924, 926, 923, 924, 927, 928, 929, 933, 935, 939, 942, 943, 946, 948, 949, 949]
```

2026-11-23 924 → 2026-12-22 949（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1e2b7d41cc61` · [字段定义](../../DATASET.md)*
