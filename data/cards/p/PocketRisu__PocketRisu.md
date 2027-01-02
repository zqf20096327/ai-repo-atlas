# PocketRisu/PocketRisu

⭐ 493 · TypeScript · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/PocketRisu/PocketRisu) · [官网](https://pocketrisu.com/) · 个人维护

**自托管的 AI 角色扮演聊天平台，可在 PC 或个人服务器上运行**

基于 RisuAI 派生的自托管角色扮演聊天平台，用户在个人电脑或服务器上运行 Node 服务，通过浏览器在 PC、平板、手机访问。支持接入 OpenAI、Claude、Gemini、Ollama 等多家模型服务，提供世界书/长期记忆、自动翻译、正则脚本与插件、TTS、服务端备份与快照管理。角色数据存于 SQLite；RisuAI 的角色卡、预设、备份文件可整体迁移并保持双向兼容。安装细节见其安装指南文档，README 未给出具体命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持多家 AI 提供方：OpenAI、Claude、Gemini、DeepInfra、OpenRouter、Ollama 等
- 服务端持续生成：锁屏或断线后重连可恢复已完成的回复
- RisuAI 数据整体迁移，角色卡、模块、世界书、备份双向兼容
- 移动端远程访问：Quick Tunnel（URL+二维码）或 Tailscale

## 适用场景

- 在自己电脑或私人服务器上搭建角色扮演聊天服务
- 多设备访问同一份角色与聊天存档
- 从现有 RisuAI 安装迁移数据到自托管环境
- 通过 Android Termux 在手机上运行服务

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L17: PocketRisu is a self-hosted AI roleplay chat platform you run on your PC or personal server and access from PC, tab
> L47: - **Multiple AI providers**: OpenAI, Claude, Gemini, DeepInfra, OpenRouter, Ollama, and more

## 星数曲线

```mermaid
xychart-beta
    title "PocketRisu/PocketRisu 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 464 --> 495
    line [466, 467, 468, 469, 470, 473, 476, 475, 476, 477, 478, 479, 488, 492, 493, 493]
```

2026-12-04 466 → 2027-01-02 493（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `56e27fb2b730` · [字段定义](../../DATASET.md)*
