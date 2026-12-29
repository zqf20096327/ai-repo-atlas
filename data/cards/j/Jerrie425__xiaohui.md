# Jerrie425/xiaohui

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Jerrie425/xiaohui) · 个人维护 · 中文 README

**Apple 芯片 Mac 上的微信 AI 自动回复助手**

面向 Apple 芯片 Mac 用户的微信 AI 助手，提供回复草稿生成与指定单聊/群聊的自动回复（文字或语音）。语音由 MLX 在本机运行 VoxCPM2 合成，支持参考音与 LoRA 微调音色；文本回复可配置 DeepSeek、OpenAI GPT、Claude 等多家服务商接口及兼容 OpenAI 的自定义接口。通过 macOS 辅助功能与屏幕录制权限操作微信，发送语音需安装 BlackHole 2ch 虚拟麦克风。需 macOS 15+，提供 DMG 安装包与源码构建两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MLX 本机运行 VoxCPM2 语音合成，支持参考音与 LoRA 微调，录音不上传
- 支持 DeepSeek、OpenAI GPT、Claude、豆包、阿里云百炼千问、Grok、Gemini 多服务商
- 多会话自动回复，可逐会话切换文字或语音
- API 密钥存入 macOS 钥匙串，录音和音色文件留在本机

## 适用场景

- 在 Mac 上用 AI 起草微信回复并复制发送
- 对指定群聊或单聊开启文字或语音自动回复
- 用自己的录音克隆音色生成微信语音

## 场景标签

`AI 助手` `语音合成` `微调` · 领域:对话与助手

## 证据(README 行号)

> L3:  Apple 芯片 Mac 上的微信 AI 助手。帮你起草回复，也能在指定的单聊和群聊中自动回复文字或语音。
> L25: 也可以用自己的录音或已获授权的音色。小回通过 MLX 在本机运行 VoxCPM2，录音不会上传。

## 星数曲线

```mermaid
xychart-beta
    title "Jerrie425/xiaohui 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 4 --> 9
    line [5, 6, 7, 8, 8]
```

2026-12-23 5 → 2026-12-29 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4b0ab0173dbf` · [字段定义](../../DATASET.md)*
