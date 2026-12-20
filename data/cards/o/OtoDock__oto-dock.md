# OtoDock/oto-dock

⭐ 209 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/OtoDock/oto-dock) · [官网](https://otodock.io) · 组织维护

**企业自托管多 agent 平台：让团队的 agent 在聊天、定时、电话与自有机器上工作**

自托管的 agent 运行平台：一台服务器承载 agent、成员、文件与密钥，并在用户自有机器上运行 Claude Code 或 Codex 会话。支持多租户与四种共享模式、每 agent 的角色权限、定时/webhook 触发任务、会议与委派、agent 构建并部署应用、电话接入（Twilio/Asterisk/FreePBX），以及内核沙箱、网络隔离、密钥占位符替换、SSO 与成本预算等安全机制。通过安装脚本以 Docker 部署，另提供 iOS/Android 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多租户设计：四种模式决定 agent 共享方式与工作区归属
- 会话在自有机器（macOS/Linux/Windows）运行，聊天可跨机迁移
- agent 可定时、webhook 触发运行，并可构建和部署内外部应用
- 安全机制：内核沙箱、网络隔离、密钥不进入会话、SSO 与成本预算

## 适用场景

- 企业团队在同一平台协作使用和共享 agent
- 让 agent 按定时或触发器无人值守执行任务
- 通过自然语言让 agent 搭建内部或对外应用
- 给 agent 接电话线路，提供语音客服或外呼

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The self-hosted platform for your company's AI agents.
> L53: One server runs the platform. It keeps your agents, your people, your files
> L54: and your keys. It runs every Claude Code and Codex session on one of your

## 星数曲线

```mermaid
xychart-beta
    title "OtoDock/oto-dock 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-20"]
    y-axis "stars" 201 --> 210
    line [202, 203, 204, 205, 206, 207, 208, 207, 208, 209, 209]
```

2026-11-21 202 → 2026-12-20 209（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1302499c546e` · [字段定义](../../DATASET.md)*
