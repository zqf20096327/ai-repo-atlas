# hehehai/VoxtMini

⭐ 977 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/hehehai/VoxtMini) · [官网](https://actnow.dev/voxtmini) · 个人维护 · 中文 README

**macOS 本地语音输入工具：任意应用中转写、翻译、改写**

Voxt 的 Go 重写版，行为延续 Voxt 但设置更少。在任意应用中按快捷键说话，文本出现在光标处；提供转写（边说边出文本，可选语言模型清理）、翻译（英/中/日，可选中文本快捷键翻译）、改写（口述修改所选文本，答案卡片中追问）三类功能，另含按应用组配置的增强、自定义词条典与带录音的历史记录。本地模型基于 MLX 运行 Qwen3-ASR/Whisper 与语言模型，可选远程服务按功能启用。需 Apple silicon 与 macOS 15+，Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型默认路径：Qwen3-ASR/Whisper 语音与 Qwen3.5、Hy-MT2 等语言模型，基于 MLX
- 转写/翻译/改写三模式，全局快捷键在任意应用内出文本
- 自定义词条典（分类、使用计数、按组词条）与带录音回放的历史记录
- 中文结果固定为简体；音频文本默认留在本机，密钥存 Keychain

## 适用场景

- 在任意应用中口述输入替代打字
- 口述内容直接译成英/中/日
- 选中文本后用语音指令改写措辞或生成新文本

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: Voice input for macOS on local models: press a shortcut in any app, speak, and the text appears at your cursor.
> L57: - **Local** (the default): Qwen3-ASR and Whisper for speech, Qwen3.5, Hy-MT2 and more for language, on MLX. Downloa
> L59: - **Remote** (only if you choose one, per feature): OpenAI, Gemini, Anthropic, DeepSeek, Doubao, Alibaba Cloud and 

## 星数曲线

```mermaid
xychart-beta
    title "hehehai/VoxtMini 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 924 --> 981
    line [928, 930, 931, 932, 934, 936, 951, 953, 955, 957, 959, 961, 962, 963, 967, 968, 977, 977]
```

2026-12-02 928 → 2027-01-01 977（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bcc4ff33248c` · [字段定义](../../DATASET.md)*
