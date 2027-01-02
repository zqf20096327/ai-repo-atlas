# openclaw-easy/openclaw-easy-desktop

⭐ 33 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/openclaw-easy/openclaw-easy-desktop) · [官网](https://openclaw-easy.com) · 组织维护 · 中文 README

**把 AI 助手接入聊天应用的开源桌面安装器，无需终端**

OpenClaw 开源 agent 引擎的桌面封装（Electron），内置上游核心，用户像普通程序一样安装后选择 AI（本机 Ollama 模型、已有账号或自己的 API key），扫码即可在 WhatsApp、Telegram、Discord、微信、飞书等聊天应用中获得助手。本仓库构建可读版本：无注册、无遥测、密钥存本机；官网安装器另含可选托管 AI 与使用数据。从源码构建需 Node 24/26 与 pnpm 12，自建安装器未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 OpenClaw 引擎，支持 7 个聊天应用的应用内配置
- 三种 AI 接入方式：Ollama 本地模型（无 key）、已有账号（ChatGPT/OpenRouter/Grok/GitHub Copilot）、自有 API key
- 支持多 agent、定时任务、记忆管理、ClawHub 技能插件与权限控制
- 内置聊天界面、Whisper 本地语音输入、6 种界面语言

## 适用场景

- 不动终端配置，把 AI 助手接到自己的 WhatsApp 或 Telegram
- 用自己的电脑跑本地模型，避免对话数据发给云服务商
- 在 Discord/Slack 群里部署只回答已批准用户的机器人

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L29: **OpenClaw Easy** is that same engine wrapped in a desktop app. You install it like any other
> L31: scan a QR code, and your messaging apps have an AI assistant. The OpenClaw core ships inside the
> L44:  OpenRouter, Grok or GitHub Copilot), **your own API key**, or **a model on this computer** with

## 星数曲线

```mermaid
xychart-beta
    title "openclaw-easy/openclaw-easy-desktop 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-22", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 28 --> 34
    line [29, 30, 32, 33, 33]
```

2026-12-04 29 → 2027-01-02 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `e8a45e0bd2d1` · [字段定义](../../DATASET.md)*
