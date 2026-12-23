# hehehai/VoxtMini

⭐ 963 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/hehehai/VoxtMini) · [官网](https://actnow.dev/voxtmini) · 个人维护 · 中文 README

**macOS 本地模型语音输入工具：快捷键说出即转写**

运行于 macOS 的语音输入应用：在任意应用中按快捷键说话，文字即出现在光标处。提供三种核心功能——转写（实时文字，可选 LLM 清理口头填充词与标点）、翻译（译为英/中/日文）、改写（口述修改所选文本），另带应用增强、自定义词典（人名与术语）和历史回放与追问。模型默认本地运行于 Apple silicon 的 MLX（Qwen3-ASR、Whisper 等），可按功能切换 Apple 或远程服务；音频与文字默认留在本机，密钥存于 Keychain。以 Go 重写自 Voxt。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任意应用内快捷键语音输入，实时转写并可由 LLM 清理标点与填充词
- 本地模型默认运行于 MLX（Qwen3-ASR、Whisper、Qwen3.5 等），按需下载
- 支持端词停止录音（如"完毕"）与自定义词典纠正人名术语
- 按功能可选远程服务，密钥存 Keychain，无账号与分析

## 适用场景

- 在任意应用中用语音代替打字输入文字
- 口述内容实时翻译成英文、中文或日文
- 选中文字后口述指令进行改写或提问
- 为语音识别定制人名与专业术语词典

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: Voice input for macOS on local models: press a shortcut in any app, speak, and the text appears at your cursor.
> L22: **Transcribe — speech to text**
> L57: - **Local** (the default): Qwen3-ASR and Whisper for speech, Qwen3.5, Hy-MT2 and more for language, on MLX. Downloa

## 星数曲线

```mermaid
xychart-beta
    title "hehehai/VoxtMini 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 916 --> 967
    line [920, 923, 924, 926, 927, 926, 927, 928, 930, 931, 932, 934, 936, 951, 953, 955, 957, 959, 961, 962, 963, 963]
```

2026-11-24 920 → 2026-12-23 963（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `356fa8bd82b2` · [字段定义](../../DATASET.md)*
