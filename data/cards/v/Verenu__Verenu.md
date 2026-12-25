# Verenu/Verenu

⭐ 20 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Verenu/Verenu) · [官网](https://verenu.com) · 个人维护

**开源 AI 听写应用：按住快捷键说话，整理文本输入任意应用**

基于 Tauri/Svelte/Rust/SQLite 的桌面听写应用，支持 Windows/macOS/Linux。按住全局快捷键录音，松开后本地转写或发送至所选云端转写服务，再经清理模型去除填充词、加标点、套用语气与格式规则，最后粘贴回焦点应用。数据本地优先：API 密钥存系统密钥管理器，历史存本地 SQLite；音频与文本只发往用户自选的提供商，不经作者服务器。支持 Contexts 按应用分组配置规则、自动学习手动纠正、双模型转写校对。安装需 Node.js、Rust 等从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按住快捷键的听写流：录音→转写→清理→粘贴回焦点应用
- 本地 Parakeet V3 转写与本地 LLM 清理，可全程离线
- 多提供商可选：Groq、OpenAI、Google、AssemblyAI、OpenRouter、xAI 或本地模型
- Contexts 按应用/网站分组配置语气、词汇、清理规则与片段

## 适用场景

- 在任何应用中用语音代替打字输入整理好的文本
- 完全离线环境下的本地语音转文字
- 按不同应用定制语音输入的术语与语气

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L13: Verenu is a free, open source desktop AI dictation app for Windows, macOS, and Linux, built with Tauri, Svelte, Rus
> L19: - Hold-to-record dictation with global hotkeys, plus a handsfree toggle mode
> L21: - Provider choice for transcription and cleanup, including fully local Parakeet V3 transcription and local LLM clea

## 星数曲线

```mermaid
xychart-beta
    title "Verenu/Verenu 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-25"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-26 19 → 2026-12-25 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fe8f3ea6d69e` · [字段定义](../../DATASET.md)*
