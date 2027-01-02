# CapriChooms/CapriCore

⭐ 517 · JavaScript · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/CapriChooms/CapriCore) · [官网](https://capri-core.com/) · 个人维护

**开源桌面 AI 伴侣：语音对话、本地或云端模型**

面向 Windows、macOS、Linux 与 Android 的开源桌面 AI 伴侣应用，提供 Capri 与 Johnny Silverhand 两个角色，支持语音/文字对话、长期记忆、屏幕观察、计算机控制、剪辑、Spotify 控制等 28 个技能。架构为 Electron → OpenClaw 会话 → 本地 llama.cpp 或用户自选 API 提供商。提供各平台安装包，Android 可脱离 PC 独立运行部分离线功能；Linux 与 macOS 标注为实验性。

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

- 28 个技能：语音输入/朗读、屏幕观察、计算机控制、剪辑、文件访问、Local Brain 文档检索等
- 本地模型经 llama.cpp 运行，或接入用户自选的 API 提供商
- QR 码配对 Android 手机，可请求 PC 快照并远程设置提醒
- 两个角色各有独立对话历史与记忆，支持 2D/3D 形象与表情

## 适用场景

- 在桌面上与本地运行的模型进行语音对话
- 用语音让 AI 打开应用、操作界面或剪辑刚发生的内容
- 手机与 PC 配对，在手机上继续桌面对话或设置提醒
- 把文档放进 Brain 文件夹，向 AI 提问并检索相关片段

## 场景标签

`AI 助手` `语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14:  An open-source AI companion for desktop and Android. Talk to Capri or Johnny by voice or text. Run a model on your
> L177: Electron sends each message to the active character’s OpenClaw session. The session routes the request to llama.cp

## 星数曲线

```mermaid
xychart-beta
    title "CapriChooms/CapriCore 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 436 --> 524
    line [443, 448, 455, 458, 461, 463, 473, 478, 482, 483, 486, 485, 486, 490, 492, 494, 496, 497, 498, 501, 508, 516, 517, 517]
```

2026-12-03 443 → 2027-01-02 517（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4c5ac7f16ca4` · [字段定义](../../DATASET.md)*
