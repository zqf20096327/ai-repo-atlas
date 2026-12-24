# awizemann/scarf

⭐ 950 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/awizemann/scarf) · [官网](https://awizemann.github.io/scarf/) · 个人维护

**Hermes AI agent 的原生 macOS/iOS 客户端：会话、内存、cron、MCP 可视化管理**

为 Hermes 终端/消息代理提供的原生 Swift 6/SwiftUI 客户端，覆盖 macOS 15+ 与 iOS 18.6+。通过读取本地 ~/.hermes/ 或 SSH 连接远程主机，提供会话浏览、成本/token 仪表盘、内存与技能编辑、cron 与 MCP 服务器管理、平台配置等界面；聊天支持 ACP 流式与内嵌终端两种模式。按主机 Hermes 版本做能力门控（v0.6–v0.21+），状态只读、管理操作经 hermes CLI 写入。macOS 提供下载包，iOS 版 ScarfGo 上架 App Store，构建需 Xcode 16+。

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

- 多窗口多服务器：本地 ~/.hermes/ 自动识别，远程主机经 SSH（支持 ssh config/agent/ProxyJump）
- Rich Chat（ACP 流式）与真实终端（SwiftTerm）双聊天模式，含工具调用可视化与权限审批
- 仪表盘提供 token 用量、按模型成本分解、活动热力图与 7/30/90 天过滤
- 本地模型发现支持 Ollama、LM Studio、vLLM、llama.cpp，并含上下文窗口与视觉能力提示

## 适用场景

- 在 Mac GUI 中查看和管理多台机器上的 Hermes agent 会话与配置
- 通过 iPhone（ScarfGo）经 SSH 远程聊天和操作 Hermes 服务器
- 追踪 agent 的 token 消耗与成本分解
- 集中管理 MCP 服务器、cron 任务与消息平台接入

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  The native Mac &amp; iOS app for your Hermes AI agent.
> L37: - **Full control.** Chat with rich streaming (ACP) or a real terminal, edit memory and skills, manage cron, gateway
> L117: Scarf is a multi-window app — each window binds to one Hermes server. Your local `~/.hermes/` appears automaticall

## 星数曲线

```mermaid
xychart-beta
    title "awizemann/scarf 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 921 --> 952
    line [926, 923, 924, 927, 928, 929, 933, 935, 939, 942, 943, 946, 948, 949, 950, 950]
```

2026-11-25 926 → 2026-12-24 950（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `79ce0e816d03` · [字段定义](../../DATASET.md)*
