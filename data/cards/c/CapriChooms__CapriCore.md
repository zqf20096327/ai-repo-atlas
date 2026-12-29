# CapriChooms/CapriCore

⭐ 508 · JavaScript · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/CapriChooms/CapriCore) · [官网](https://capri-core.com/) · 个人维护

**跨平台开源 AI 桌面伴侣，语音/文本对话与本地模型运行**

面向 Windows、Linux、macOS 与 Android 的桌面 AI 伴侣应用，提供 Capri 与 Johnny Silverhand 两个角色，支持语音输入、朗读回复、对话记忆、屏幕观察、文件访问、定时提醒等 28 个技能。消息经 Electron 发送到 OpenClaw 会话，再路由至本地 llama.cpp 或用户自选的 API 提供方；16 GB 内存无独显时建议 2B 模型并关闭语音，或改用在线 API。Windows 提供安装包，Linux 与 macOS 标注为实验性。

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

- 本地 llama.cpp 推理与自有 API 两种模型接入方式
- 28 个技能：语音输入、屏幕观察、剪辑、计算机控制、Local Brain 文档检索等
- Android 可独立运行，通过 QR 配对连接 PC 模型或共享会话
- 角色含 3×3 表情与 3D 形象，各自保留独立对话历史与记忆

## 适用场景

- 在桌面与本地模型进行语音或文字对话
- 让角色执行打开应用、搜索网页、剪辑回放等桌面操作
- 通过手机远程使用 PC 上的模型或设置提醒

## 场景标签

`AI 助手` `语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14:  An open-source AI companion for desktop and Android. Talk to Capri or Johnny by voice or text. Run a model on your
> L171: Electron sends each message to the active character’s OpenClaw session. The session routes the request to llama.cp

## 星数曲线

```mermaid
xychart-beta
    title "CapriChooms/CapriCore 星数(近 24 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 425 --> 515
    line [432, 437, 443, 448, 455, 458, 461, 463, 473, 478, 482, 483, 486, 485, 486, 490, 492, 494, 496, 497, 498, 501, 508, 508]
```

2026-11-30 432 → 2026-12-29 508（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1c41bbc8f78b` · [字段定义](../../DATASET.md)*
