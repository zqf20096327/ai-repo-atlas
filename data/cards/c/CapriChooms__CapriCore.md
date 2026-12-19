# CapriChooms/CapriCore

⭐ 492 · JavaScript · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/CapriChooms/CapriCore) · [官网](https://capri-core.com/) · 组织维护

**开源 AI 桌面伴侣应用：语音/文字对话本地或云端模型**

运行在 Windows、macOS 与 Linux 桌面上的开源 AI 伴侣应用，提供 Capri（2D）与 Johnny Silverhand（3D）两个角色，各自保留独立会话历史与记忆。用户可文字或语音对话，回复来自本地模型（llama.cpp 服务器读取 GGUF）或外部 API 提供商。内置 25 个技能，包括语音输入、屏幕窗口共享观察、Local Brain 本地文档索引问答、随音乐节拍动作。架构为 Electron 应用经 OpenClaw 会话转发消息。提供安装包，Linux/macOS 构建标注为实验性，为 Cyberpunk 2077 的非官方粉丝项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型（llama.cpp/GGUF）或外部 API 两种回复来源
- 25 个技能：语音输入、屏幕观察、Local Brain 文档问答、音乐节拍动作
- 两个角色各自独立的会话历史与记忆
- 提供 Windows/Linux/macOS 安装包与源码构建指引

## 适用场景

- 在桌面与 AI 角色进行语音或文字对话
- 用本地模型离线处理聊天，不依赖云端
- 向角色共享窗口并询问界面报错含义
- 把本地手册放进 Local Brain 并检索原文核对回答

## 场景标签

`AI 助手` `语音 Agent` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5:  An open-source AI companion who lives on your desktop.
> L6: Chat with Capri or Johnny by text or voice. Run a model on your computer or connect a provider you already use.
> L81: The Electron app passes messages to a separate OpenClaw session for each character. Follow a reply through the loca

## 星数曲线

```mermaid
xychart-beta
    title "CapriChooms/CapriCore 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 217 --> 514
    line [241, 293, 318, 363, 392, 406, 412, 420, 425, 432, 437, 443, 448, 455, 458, 461, 463, 473, 478, 482, 483, 486, 485, 486, 490]
```

2026-11-20 241 → 2026-12-19 490（+249）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `939aa4d3c511` · [字段定义](../../DATASET.md)*
