# JerryXiong/agy-bot

⭐ 75 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/JerryXiong/agy-bot) · 个人维护 · 中文 README

**面向 Google AI 订阅者的 macOS/iPhone/Web 多 Agent 消息客户端**

纯 Node.js ESM 实现的多 Agent 聊天服务端，配合原生 SwiftUI macOS 应用、iOS 17+ 伴侣应用与 Web/PWA 控制台。模型路由分两条通道：官方 Antigravity ACP（`agy acp --stdio`，仅绑定 127.0.0.1）复用 Antigravity 订阅配额；本地 OpenAI 兼容端点（oMLX/LM Studio/Ollama/自定义）。默认仅有 Chief (CEO) 编排者，按需创建专家 bot 与群组，支持工具调用审批、文件/图片附件、Apple 听写与中英双语界面。数据经 `node:sqlite` 存本地，无外部 npm 依赖；未公证的 DMG 首次启动需手动放行 Gatekeeper。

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

- 经官方 ACP 通道复用 Antigravity 订阅模型配额
- 本地 OpenAI 兼容端点路由（oMLX/LM Studio/Ollama）
- Chief 委派模式：按需创建专家 bot 与群组聊天
- macOS DMG、iOS IPA（SideStore/AltStore/侧载）与 Web/PWA 客户端

## 适用场景

- 用自己的 Antigravity 订阅搭建多 bot 工作区
- 敏感对话路由到本地模型避免上云
- 通过 Tailscale 在 iPhone 上远程使用主机 Mac 的 bot
- 在群聊中 @bot 委派多步任务并跟踪执行

## 场景标签

`多智能体` `模型网关` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L5: A **Grok-style native macOS, iPhone & Web AI messenger** built for **Google AI & Antigravity subscribers** — powered
> L20: - **Privacy-First Local LLM Support**: Route specialist bots (such as casual chat or sensitive local tasks) to your
> L21: - **Clean CEO-First Onboarding, Delegation & Group Chats**: Starts with a single **Chief (CEO)** orchestrator. In *

## 星数曲线

```mermaid
xychart-beta
    title "JerryXiong/agy-bot 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 48 --> 77
    line [50, 69, 75, 75]
```

2026-12-21 50 → 2026-12-24 75（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `8f4fa362d396` · [字段定义](../../DATASET.md)*
