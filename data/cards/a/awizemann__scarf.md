# awizemann/scarf

⭐ 948 · Swift · MIT · 推送 2026-12-11 · [GitHub](https://github.com/awizemann/scarf) · [官网](https://awizemann.github.io/scarf/) · 个人维护 · 中文 README

**Hermes AI agent 的原生 macOS/iOS 图形客户端**

为终端型 Hermes agent 提供原生 GUI（Swift 6/SwiftUI，非 Electron）：以侧边栏呈现项目、会话、仪表盘、记忆、技能、cron、MCP 服务器等管理面，聊天走 ACP 流式或内嵌终端；本地读取 ~/.hermes/，远程主机经系统 SSH 连接，Hermes 状态只读打开、管理操作经 hermes CLI 写入。按主机 Hermes 版本做能力门控（v0.6–v1.0 兼容表）。iOS 伴侣应用 ScarfGo 上架 App Store，提供手机端 SSH 连接、聊天与端上语音识别。macOS 收集可退出的匿名使用统计。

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

- 多窗口多服务器：本地 + SSH 远程，无中间服务
- Rich Chat 走 ACP 协议，含工具调用可视化与权限审批
- 模型面板提供本地模型发现（Ollama/LM Studio/vLLM/llama.cpp）
- 版本自适应 UI，Hermes v0.6–v1.0 能力门控

## 适用场景

- 在 Mac 上以 GUI 管理多台主机的 Hermes agent 会话与配置
- 用 iPhone 通过 SSH 随时查看项目仪表盘并续聊
- 查看 token 用量与按模型成本分解
- 图形化管理 MCP 服务器、cron 与消息平台接入

## 场景标签

 · 领域:AI agent 工具/客户端

## 证据(README 行号)

> L5:  The native Mac &amp; iOS app for your Hermes AI agent.
> L37: - **Full control.** Chat with rich streaming (ACP) or a real terminal, edit memory and skills, manage cron, gateway
> L117: Scarf is a multi-window app — each window binds to one Hermes server. Your local `~/.hermes/` appears automaticall

## 星数曲线

```mermaid
xychart-beta
    title "awizemann/scarf 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 914 --> 951
    line [917, 918, 924, 926, 923, 924, 927, 928, 929, 933, 935, 939, 942, 943, 946, 948, 948]
```

2026-11-20 917 → 2026-12-19 948（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `521e2ce2838b` · [字段定义](../../DATASET.md)*
