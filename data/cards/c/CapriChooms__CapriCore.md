# CapriChooms/CapriCore

⭐ 508 · JavaScript · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/CapriChooms/CapriCore) · [官网](https://capri-core.com/) · 组织维护

**桌面 AI 伴侣应用：语音对话、记忆笔记与本地/云模型接入**

面向个人用户的开源桌面 AI 伴侣，提供 Capri 与 Johnny Silverhand 两个角色，支持语音输入与朗读、本地笔记检索（Local Brain）、屏幕共享观察、游戏片段录制等 28 项技能。本地通过 llama.cpp 服务器运行 GGUF 模型，也可接入用户自选的 API 提供商；架构为 Electron 应用经 OpenClaw 会话与模型后端通信。提供 Windows/Linux/macOS 安装包与 Android 伴侣应用，Linux/macOS 版本标注为实验性，GPL-3.0-only 许可，为非官方粉丝项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个角色（2D Capri 与 3D Johnny Silverhand），各自独立对话历史与记忆
- 28 项技能目录：语音、屏幕观察、Local Brain 笔记问答、剪辑、Telegram 等
- 本地 llama.cpp 服务器或自选 API 提供商两种模型接入方式
- 支持离线本地文本聊天，Android 手机可扫码配对联动

## 适用场景

- 在桌面上与角色语音对话并让角色随音乐起舞
- 把说明书放进 Local Brain 后向角色提问并跳转到对应段落
- 游戏时说一句话保存前一段的 MP4 片段
- 通过 Telegram 机器人让访客与角色聊天而不共享自己的对话

## 场景标签

`AI 助手` `语音 Agent` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L5:  An open-source AI companion for your desktop. Talk to Capri or Johnny, look up your notes, or save the last minute 
> L26: 2. **Pick a model.** With 16 GB of RAM and no dedicated GPU, start with a 2B model and leave voice off. To skip the
> L117: The Electron app passes messages to a separate OpenClaw session for each character. Follow a reply through the loc

## 星数曲线

```mermaid
xychart-beta
    title "CapriChooms/CapriCore 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 412 --> 509
    line [420, 425, 432, 437, 443, 448, 455, 458, 461, 463, 473, 478, 482, 483, 486, 485, 486, 490, 492, 494, 496, 497, 498, 501]
```

2026-11-28 420 → 2026-12-27 501（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `331c6d8c9257` · [字段定义](../../DATASET.md)*
