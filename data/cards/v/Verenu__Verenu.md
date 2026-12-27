# Verenu/Verenu

⭐ 20 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Verenu/Verenu) · [官网](https://verenu.com) · 个人维护

**开源桌面 AI 听写应用：按住快捷键说话，清洗后文本贴入任意应用**

基于 Tauri/Svelte/Rust/SQLite 的跨平台（Windows/macOS/Linux）听写工具，本机录音后可选择本地转写或云端转写供应商，再经清理模型去除填充词、调整标点、语气与格式，最后粘贴回焦点应用。数据本地优先：API 密钥存于系统凭据管理器，历史记录存本地 SQLite，录音与文本只发送给用户选择的供应商。通过 Contexts 按应用/网站分组配置语气、词汇与片段；自称是闭源听写产品 Wispr Flow 的开源替代，MIT 许可，无订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 按住热键录音，转写+清理后自动粘贴到焦点应用
- 支持本地转写与清理（默认 parakeet-v3 / qwen2.5-3b-instruct）及多云供应商自定义端点
- Contexts 按应用/网站分组配置语气、清理规则、词汇与片段
- 本地优先：密钥入系统凭据库，历史存本地 SQLite，支持局域网/Tailscale 设备同步

## 适用场景

- 在任意应用中用语音快速输入并自动整理成格式化文本
- 按不同应用/网站配置不同的语气与词汇表
- 希望语音数据不出本地的离线听写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L13: Verenu is a free, open source desktop AI dictation app for Windows, macOS, and Linux, built with Tauri, Svelte, Rus
> L74: 2. When you release, it either transcribes locally or sends the audio to your chosen cloud transcription provider.
> L75: 3. If cleanup is enabled, it sends the resulting raw text to your chosen cleanup model so filler words, punctuation

## 星数曲线

```mermaid
xychart-beta
    title "Verenu/Verenu 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-27"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-28 19 → 2026-12-27 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `e9d52742066c` · [字段定义](../../DATASET.md)*
