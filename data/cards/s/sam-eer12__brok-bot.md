# sam-eer12/brok-bot

⭐ 4 · Swift · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/sam-eer12/brok-bot) · [官网](https://brokbot.vercel.app) · 个人维护

**macOS 本地优先的个人 AI Agent 工作区，编排多代理自动化桌面工作流**

纯 Swift 编写的 macOS 14+ 原生应用（无 Electron、零遥测），提供主协调助手与自定义多代理团队协作的 Swarm Board（@mention、coordinator-worker、peer-review 工作流），每回合带 Git 快照可一键撤销。模型侧采用 BYOK 路由：内置 OpenAI、Anthropic 客户端，兼容 40+ OpenAI 兼容提供商，并内置 llama.cpp 本地服务器。安全上凭据存于 macOS Keychain 不进入提示词，配合 Autonomy Dial 与动作审批卡；另提供 WebKit 浏览器自动化、4 种 computer-use 环境及 Mail/Calendar 等 Mac 原生连接器。需从源码构建或下载 release。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多代理 Swarm Board 协作，每回合 Git 快照支持一键撤销回合
- BYOK 多提供商路由 + 内置 llama.cpp 本地服务器 + SQLite 成本账本
- 凭据留存 Keychain、动作级审批卡的 Trust & Vault 安全门
- WebKit 多标签浏览器代理与 4 种本地 computer-use 环境

## 适用场景

- 在 Mac 上用本地或云端模型自动化日常桌面工作流
- 搭建多个代理协作完成分步骤任务
- 让代理自动操作浏览器完成登录、表单等页面操作
- 通过 Mail/Calendar/Messages 等原生连接器管理事务

## 场景标签

`多智能体` `浏览器自动化` `GUI 自动化` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L13: **An open-source, native macOS personal AI agent and multi-agent workspace.**
> L15: Brok Bot is a pure-Swift macOS 14+ application (Apple Silicon) with zero Electron overhead, zero platform fees, and
> L20: - **Pure-Swift BYOK & Local Models:** Native Swift streaming and tool-calling clients for **OpenAI Chat Completions

## 星数曲线

```mermaid
xychart-beta
    title "sam-eer12/brok-bot 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-23 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bb68ae9fc884` · [字段定义](../../DATASET.md)*
