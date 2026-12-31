# JerryXiong/agy-bot

⭐ 79 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/JerryXiong/agy-bot) · 个人维护 · 中文 README

**面向 Google AI 订阅者的多端多 agent AI 聊天客户端**

为 Google AI / Antigravity 订阅者构建的 macOS/iPhone/Android/Web 原生 AI 消息应用：通过官方 ACP 接口（agy acp --stdio）接入 Antigravity 订阅模型，并支持将 bot 路由到本地 OpenAI 兼容服务。以单个 Chief（CEO）编排者启动，按需创建专家 bot 与群组，支持 Chief 委派模式、工具调用内联审批、文件/图片附件、定时任务、Tailscale QR 配对。零 npm 依赖，Node.js >= 22.13，数据本地 SQLite 存储；macOS DMG 为 ad-hoc 签名，需绕过 Gatekeeper 提示。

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

- 通过官方 Antigravity ACP（agy acp --stdio）接入订阅模型，绑定 127.0.0.1
- 本地 OpenAI 兼容后端路由（oMLX / LM Studio / Ollama / 自定义端点）
- Chief 委派模式：创建专家 bot、多步任务委派与群组 @提及
- 定时任务调度器与 Grok Bot 人格/记忆/例程导入向导

## 适用场景

- 用自己的 Antigravity 订阅搭建多 bot 协作工作区
- 敏感对话路由到本地模型，不离开本机
- 在 iPhone/Android 上通过 Tailscale 远程访问 Mac 上的 bot 团队
- 设置定时例程让 bot 自动执行并汇报

## 场景标签

`多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L5: A **Grok-style native macOS, iPhone, Android & Web AI messenger** built for **Google AI & Antigravity subscribers** 
> L21: - **Clean CEO-First Onboarding, Delegation & Group Chats**: Starts with a single **Chief (CEO)** orchestrator. In *

## 星数曲线

```mermaid
xychart-beta
    title "JerryXiong/agy-bot 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 48 --> 81
    line [50, 69, 75, 76, 77, 79, 79]
```

2026-12-21 50 → 2026-12-31 79（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `057ce741e614` · [字段定义](../../DATASET.md)*
