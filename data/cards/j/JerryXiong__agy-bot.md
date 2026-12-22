# JerryXiong/agy-bot

⭐ 69 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/JerryXiong/agy-bot) · 个人维护 · 中文 README

**面向 Antigravity 订阅者的 Telegram 风格多 Agent 聊天工作台**

运行在 Antigravity 内的 Telegram 风格多机器人 IM 工作台：通过官方 ACP（agy acp --stdio）接入 Antigravity 订阅模型（Gemini 系列、Claude Opus/Sonnet 等），并可将专家机器人路由到本地 OpenAI 兼容服务（oMLX/LM Studio/Ollama）。提供 Chief 委派模式、群聊 @mention 路由、工具调用审批、文件/图片附件、双语 UI；以 macOS 原生 App（DMG）、iOS 配套 App（IPA）与 Antigravity 插件（git clone/zip/agy plugin install）形式分发，需 Antigravity CLI 与 Node.js ≥22.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复用 Antigravity 订阅模型，经官方 ACP 接口运行（127.0.0.1 绑定、不提取 OAuth token）
- Chief Delegation 模式：主控机器人派发多步任务给专家机器人并汇总报告
- 本地 OpenAI 兼容端点路由（oMLX/LM Studio/Ollama），敏感提示不出本机
- macOS SwiftUI 原生 App + iOS 17 配套 App（Tailscale QR 配对）+ Web/PWA 客户端

## 适用场景

- 在自有多机器人工作区里使用 Antigravity 订阅模型对话与执行工具
- 用主控机器人把多步任务委派给多个专家机器人并汇总结果
- 通过本地模型处理不想离开本机的私人对话

## 场景标签

`多智能体` `聊天机器人` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: A Telegram-style multi-agent IM workbench inside **Antigravity**, powered by **Official Antigravity ACP (`agy acp --
> L21: - **Clean CEO-First Onboarding, Delegation & Group Chats**: Starts with a single **Chief (CEO)** orchestrator. In *

## 星数曲线

```mermaid
xychart-beta
    title "JerryXiong/agy-bot 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 49 --> 70
    line [50, 69]
```

2026-12-21 50 → 2026-12-22 69（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `dc5879719754` · [字段定义](../../DATASET.md)*
