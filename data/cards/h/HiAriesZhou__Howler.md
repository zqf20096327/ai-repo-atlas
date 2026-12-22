# HiAriesZhou/Howler

⭐ 24 · Swift · MIT · 推送 2026-12-21 · [GitHub](https://github.com/HiAriesZhou/Howler) · [官网](https://howler.arieszhou.com) · 个人维护 · 中文 README

**阅后即焚的 macOS 菜单栏快速 AI 问答信笺**

一款 macOS 14+ 菜单栏应用：按 ⌥H 唤出羊皮纸信笺，提问后以羽笔流式写出模型回答，按 Esc 关闭并立即清除对话。支持预设 OpenAI/Anthropic/Gemini/xAI/DeepSeek/OpenRouter 或自定义 base URL 与请求格式，密钥存入 macOS Keychain，请求直连服务不经中继；支持粘贴长文/图片与屏幕区域截图作为附件。无 Dock 图标、无日志遥测、不保存聊天记录。通过 Homebrew cask 或 dmg 安装，唯一依赖 Sparkle 用于自更新。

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

- ⌥H 全局唤出、Esc 关闭即清空对话的阅后即焚机制
- 支持 6 家预设服务商与自定义 base URL/请求格式，密钥存 Keychain
- 粘贴长文/图片与区域截图自动封蜡为附件
- 无日志、无遥测、不保存聊天历史

## 适用场景

- 随手问 AI 一个快速问题且不留痕
- 截图后立即让模型解释选中区域
- 用自己的 API key 直连各家模型服务

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  Burn after reading.
> L53: When Howler detects models in a running local Magpie app, Settings → General offers **Subscription**. Pick a model 
> L80: |`format`|`chat-completions` (OpenAI and compatible, including local Ollama / LM Studio), `anthropic-messages`, `ge

## 星数曲线

```mermaid
xychart-beta
    title "HiAriesZhou/Howler 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-13", "2026-12-22"]
    y-axis "stars" 20 --> 25
    line [21, 23, 24, 24]
```

2026-11-23 21 → 2026-12-22 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fe7be060ff92` · [字段定义](../../DATASET.md)*
