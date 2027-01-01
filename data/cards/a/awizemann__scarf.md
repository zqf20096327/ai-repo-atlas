# awizemann/scarf

⭐ 950 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/awizemann/scarf) · [官网](https://awizemann.github.io/scarf/) · 个人维护 · 中文 README

**为 Hermes AI agent 提供的原生 macOS/iOS 图形客户端**

Scarf 是连接 Hermes AI agent 的原生 Swift/SwiftUI 应用，提供多窗口、多服务器（本地与 SSH 远程）管理界面：会话浏览与导出、富聊天（ACP）与终端两种交互、记忆与技能编辑、cron 与 MCP 服务器管理、成本/令牌仪表盘。通过只读方式访问 Hermes 状态，管理操作走 hermes CLI 写入，无中间服务。配套 iPhone 应用 ScarfGo 经 SSH 连接同一批服务器。要求 macOS 15+/iOS 18.6+，从源码构建需 Xcode 16+。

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

- 多服务器管理：本地 ~/.hermes/ 与任意 SSH 远程主机，无中间服务
- Rich Chat 走 ACP 流式协议，或真终端运行 hermes chat
- 技能、记忆、cron、MCP 服务器、消息平台的 GUI 化配置
- 按主机 Hermes 版本做能力门控，v0.6–v0.21 均可连接

## 适用场景

- 用图形界面查看和管理多台机器上的 Hermes agent 会话与状态
- 在 iPhone 上通过 SSH 继续与自己的 Hermes agent 对话
- 用 GUI 编辑 memory/skills/config.yaml 而不是手写文件
- 按项目维度查看令牌用量与成本统计

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  The native Mac &amp; iOS app for your Hermes AI agent.
> L37: - **Full control.** Chat with rich streaming (ACP) or a real terminal, edit memory and skills, manage cron, gateway
> L117: Scarf is a multi-window app — each window binds to one Hermes server. Your local `~/.hermes/` appears automaticall

## 星数曲线

```mermaid
xychart-beta
    title "awizemann/scarf 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 925 --> 954
    line [927, 928, 929, 933, 935, 939, 942, 943, 946, 948, 949, 950, 951, 952, 950, 950]
```

2026-12-02 927 → 2027-01-01 950（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ee46d98f9b93` · [字段定义](../../DATASET.md)*
