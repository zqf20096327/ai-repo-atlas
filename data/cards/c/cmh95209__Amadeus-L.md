# cmh95209/Amadeus-L

⭐ 31 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/cmh95209/Amadeus-L) · [官网](https://cmh95209.github.io/Amadeus-L/) · 个人维护

**面向个人用户的《命运石之门0》Amadeus 多模态 AI 陪伴应用**

开源（AGPL-3.0）的 Steins;Gate 0 Amadeus（牧濑红莉栖）复刻应用：本地运行，包含 Live2D 立绘（口型同步、触摸反应）、GPT-SoVITS 语音合成、SQLite 聊天历史加 CharacterMemory/Qwen3-Embedding 长期记忆侧车、信任度与情绪系统、联网搜索与图片/文档/视频收发。对话响应固定先生成日语原句再翻译为 17 种显示语言。可选内置 llama.cpp 模型（Gemma 4，按显卡或 Apple Silicon 自动选配），或连接本地服务器/云端 API。提供 Windows/macOS/Linux 一键安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 llama.cpp 本地模型（Gemma 4）或可接入本地/云端模型服务
- GPT-SoVITS 5 种语言的神经语音合成与流式音频
- CharacterMemory + Qwen3-Embedding 长期记忆与 SQLite 本地历史
- Live2D 立绘带口型同步、触摸反应与情绪驱动动画

## 适用场景

- 在桌面上与 Live2D 角色进行多语言语音对话
- 本地运行不需要云端 API 的 AI 陪伴应用
- 让角色记住跨会话的事实并积累关系状态

## 场景标签

`聊天机器人` `语音合成` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L15: **Amadeus-L** is an open-source (AGPL-3.0) multimodal AI companion
> L23: - **Built-in local LLM or cloud models:** Ships with an optional built-in
> L163: For each normal response, Amadeus asks the LLM to write her reply **natively

## 星数曲线

```mermaid
xychart-beta
    title "cmh95209/Amadeus-L 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 17 --> 32
    line [18, 19, 20, 22, 24, 25, 26, 27, 28, 31]
```

2026-11-28 18 → 2026-12-27 31（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7289a59be597` · [字段定义](../../DATASET.md)*
