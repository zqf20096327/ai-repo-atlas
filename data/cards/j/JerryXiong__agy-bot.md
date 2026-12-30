# JerryXiong/agy-bot

⭐ 79 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/JerryXiong/agy-bot) · 个人维护 · 中文 README

**为 Google AI 订阅者提供的多端原生 AI 聊天应用，带多 bot 协作**

一个 Grok 风格的原生 macOS/iPhone/Android/Web AI 消息应用，通过未修改的官方 Antigravity ACP 接口（`agy acp --stdio`）复用用户已有的 Antigravity 订阅模型，并可将专科 bot 路由到本地 OpenAI 兼容服务器。核心机制：单一 Chief（CEO）编排者的多 agent 委派模式、群组聊天与 @提及、工具调用内联审批、node:sqlite 本地持久化、绑定 127.0.0.1 的隐私设计。运行需 Antigravity Desktop 与 agy CLI 已登录，Node.js >= 22.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过官方 ACP 接口复用 Antigravity 订阅模型（Gemini 4 Neon/Helium 等）
- Chief Delegation 模式：单编排者创建专科 bot 并委派多步任务
- 本地 LLM 路由（oMLX/LM Studio/Ollama），私有提示不出本机
- macOS DMG、iOS IPA、Android APK 与 Web/PWA 多端，Tailscale QR 配对

## 适用场景

- 在原生 macOS/iPhone 应用里使用 Antigravity 订阅的模型聊天
- 让 Chief bot 委派多个专科 bot 协作完成多步任务
- 把敏感对话路由到本地模型，避免提示词离开本机
- 经 Tailscale 在手机上远程访问 Mac 上的 bot

## 场景标签

`聊天机器人` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: A **Grok-style native macOS, iPhone, Android & Web AI messenger** built for **Google AI & Antigravity subscribers** 
> L21: - **Clean CEO-First Onboarding, Delegation & Group Chats**: Starts with a single **Chief (CEO)** orchestrator. In *
> L20: - **Privacy-First Local LLM Support**: Route specialist bots (such as casual chat or sensitive local tasks) to your

## 星数曲线

```mermaid
xychart-beta
    title "JerryXiong/agy-bot 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 48 --> 81
    line [50, 69, 75, 76, 77, 79]
```

2026-12-21 50 → 2026-12-30 79（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `e56469c1bf31` · [字段定义](../../DATASET.md)*
