# Verenu/Verenu

⭐ 20 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Verenu/Verenu) · [官网](https://verenu.com) · 个人维护

**开源 AI 听写桌面应用：按住快捷键说话，清理后的文本输入任意应用**

基于 Tauri/Svelte/Rust/SQLite 的跨平台桌面听写应用，覆盖 Windows、macOS 与 Linux。按住全局快捷键录音，松开后本地或云端转录，再经清理模型去除口头填充词、应用标点、语气与格式规则，粘贴回焦点应用。支持按应用分组配置语气、词表与快捷片段，API 密钥存于系统密钥管理器，历史数据存本地 SQLite。MIT 许可，README 称为 Wispr Flow 的开源替代。最新发布版 0.21.0 beta 不含 README 全部功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按住即录、松开即粘贴的全局快捷键听写与免提模式
- 转录与清理模型均可选择云端或全本地（默认本地 parakeet-v3 + qwen2.5-3b-instruct）
- Contexts 机制按应用/网站分组配置语气、规则、词表与片段
- 音频与文本仅在设备或直连所选服务商，不经自建服务器

## 适用场景

- 在任意应用中用语音输入并自动清理为格式化文本
- 按不同应用配置专属语气、术语与快捷片段
- 不希望语音数据经过第三方中转服务器的本地化听写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L13: Verenu is a free, open source desktop AI dictation app for Windows, macOS, and Linux, built with Tauri, Svelte, Rus
> L21: - Hold-to-record dictation with global hotkeys, plus a handsfree toggle mode
> L73: 1. Verenu records audio locally while you hold the hotkey.

## 星数曲线

```mermaid
xychart-beta
    title "Verenu/Verenu 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-29"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-30 19 → 2026-12-29 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c9dbd0c2db87` · [字段定义](../../DATASET.md)*
