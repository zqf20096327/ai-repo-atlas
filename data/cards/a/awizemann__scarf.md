# awizemann/scarf

⭐ 933 · Swift · MIT · 推送 2026-12-06 · [GitHub](https://github.com/awizemann/scarf) · [官网](https://awizemann.github.io/scarf/) · 个人维护

**为 Hermes AI agent 提供原生 macOS/iOS 图形管理客户端**

Scarf 是 Hermes 终端 agent 的原生 Swift/SwiftUI 客户端，提供多窗口、多服务器（本地与 SSH 远程）管理界面：会话查看与全文搜索、富文本流式聊天（ACP）与真实终端两种模式、记忆与技能编辑、cron 与 MCP 服务器管理、token/成本仪表盘、配置 YAML 编辑。对 Hermes 版本做能力探测，旧版主机隐藏新功能界面；Hermes 状态以只读方式打开，管理操作经 hermes CLI 写入。iOS 端 ScarfGo 提供 SSH 连接与设备端语音输入。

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

- 多窗口多服务器：本地 ~/.hermes/ 与任意远程主机经系统 SSH 连接
- Rich Chat（ACP 流式）与真实终端两种聊天模式，支持会话恢复与自动重连
- token/成本仪表盘、会话历史全文搜索、活动实时流
- 按主机 Hermes 版本做能力探测，界面按版本特性显隐

## 适用场景

- 用 GUI 管理本地或远程主机上的 Hermes agent 会话与配置
- 在 iPhone 上通过 SSH 随时查看项目仪表盘并继续对话
- 追踪 agent 的 token 用量与分模型成本
- 集中管理 cron、MCP 服务器与消息平台网关

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  The native Mac &amp; iOS app for your Hermes AI agent.
> L37: - **Full control.** Chat with rich streaming (ACP) or a real terminal, edit memory and skills, manage cron, gateway
> L118: Scarf is a multi-window app — each window binds to one Hermes server. Your local `~/.hermes/` appears automaticall

## 星数曲线

```mermaid
xychart-beta
    title "awizemann/scarf 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 891 --> 936
    line [894, 908, 912, 913, 914, 915, 917, 918, 924, 926, 923, 924, 927, 928, 929, 933]
```

2026-11-07 894 → 2026-12-07 933（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2a991b0c9f10` · [字段定义](../../DATASET.md)*
