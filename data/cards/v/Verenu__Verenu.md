# Verenu/Verenu

⭐ 20 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Verenu/Verenu) · [官网](https://verenu.com) · 个人维护

**开源 AI 听写应用：按住热键说话，文本润色后粘贴到任意应用**

基于 Tauri、Svelte、Rust 与 SQLite 的桌面听写应用，支持 Windows、macOS 与 Linux。按住全局热键录音后，可选择本地转写或云转写，并可经清理模型去除填充词、应用标点、语气与自定义指令，最终粘贴回焦点应用。数据本地优先：历史、设置、API 密钥均存本机，音频与文本仅发送给用户选择的提供商。提供按应用分组的 Contexts 配置、词表、自动学习修正，以及 Agent 脚本控制接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地转写（Parakeet V3）+ 本地 LLM 清理，可完全离线运行
- 多提供商可选：Groq/OpenAI/Google/AssemblyAI/OpenRouter/xAI
- Contexts 按应用分组语气、清理规则、词表与片段
- 可选双模型转写策略，两候选交由清理模型调和

## 适用场景

- 在任意应用中按热键口述并自动整理为干净文本
- 本地模型下离线听写，音频不出设备
- 为不同应用配置不同的语气与术语词表

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L13: Verenu is a free, open source desktop AI dictation app for Windows, macOS, and Linux, built with Tauri, Svelte, Rus
> L21: - Provider choice for transcription and cleanup, including fully local Parakeet V3 transcription and local LLM clea

## 星数曲线

```mermaid
xychart-beta
    title "Verenu/Verenu 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-24"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-25 18 → 2026-12-24 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6d9ccc1a9e38` · [字段定义](../../DATASET.md)*
