# brittain9/speech-kit-obsidian-plugin

⭐ 35 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/brittain9/speech-kit-obsidian-plugin) · [官网](https://community.obsidian.md/plugins/local-dictation) · 个人维护

**Obsidian 语音工具包：本地听写、转录、翻译与朗读**

Obsidian 社区插件（原名 Local Dictation），在编辑器内提供实时听写、音视频文件本地转录、YouTube 字幕导入、本地翻译与笔记朗读。听写/转录/翻译/朗读全部本地运行，无需账号、API key 或云服务，装好模型后可离线使用；可选 LLM 工具用于对文本做清理、摘要、改写。插件由 TypeScript 编写，配 Rust 原生 sidecar 执行模型，仅支持桌面端 Obsidian。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时听写与批量转录，支持 Whisper、Moonshine、Parakeet、Qwen3 ASR 等模型
- 本地翻译（Firefox Translations 96 个方向、Tencent HY-MT 2 的 38 种语言互译）与本地朗读语音
- 本地优先：媒体不离开设备，模型装好后可离线工作
- TypeScript 插件 + Rust 原生 sidecar，支持 Metal/CUDA 加速路径

## 适用场景

- 会议或访谈录音直接在笔记里转录成文字
- 在 Obsidian 中用语音写笔记而不上传音频
- 给笔记做本地翻译并朗读
- 用自定义 LLM 提示词对转录稿做摘要或改写

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: Dictate live. Transcribe audio and video files. Bring YouTube captions into your notes. Translate text. Listen to no
> L92: Dictation, local file transcription, translation, and read aloud require no account, API key, usage credits, or clo
> L53: **Refine.** Optional LLM tools can clean up, summarize, restructure, or transform text with your own prompts.

## 星数曲线

```mermaid
xychart-beta
    title "brittain9/speech-kit-obsidian-plugin 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-23", "2026-12-03", "2026-12-06", "2026-12-08"]
    y-axis "stars" 26 --> 36
    line [27, 28, 29, 30, 32, 33, 34, 35, 35]
```

2026-11-08 27 → 2026-12-08 35（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1a44c415cf0f` · [字段定义](../../DATASET.md)*
