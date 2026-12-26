# salem-m87/mpv-live-subtrans

⭐ 3 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/salem-m87/mpv-live-subtrans) · 个人维护

**为 mpv 用户提供实时 AI 字幕翻译（默认 Gemini）**

mpv 播放器的独立插件：观看时通过 Ctrl+t 实时流式翻译内嵌或外挂字幕，默认使用 Google Gemini，也支持任何 OpenAI 兼容接口（OpenAI、DeepSeek、Groq、OpenRouter、本地 Ollama）。纯 Python 标准库实现，零 pip 依赖；逐行 1-to-1 锁定防时序漂移、漏行自动微请求补齐、断点续译、多模型故障轮换，结果保存为 RTL 适配的 .ar.srt 文件且不修改原视频。支持双语字幕、SDH 清理、uosc 可选集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零外部依赖：仅用 Python 3.8+ 标准库运行翻译引擎
- 逐行 NDJSON 锁定与漏行 Micro-Patch 自动恢复
- 断点续译与多模型 Circuit Breaker 故障轮换（180 秒冷却）
- 内置 SRT/VTT/ASS 解析器，外挂字幕与 HTTP 链接无需 ffmpeg

## 适用场景

- 看外语电影时实时生成阿拉伯语字幕
- 为视频自动生成可永久保留的 .ar.srt 译文文件
- 本地 Ollama/LM Studio 模型做离线字幕翻译

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L23: **`mpv-live-subtrans`** هو إضافة مستقلة ومتكاملة لمشغّل `mpv` تترجم مسارات الترجمة (المدمجة داخل الفيديو أو الخارجي
> L129: **`mpv-live-subtrans`** is a self-contained, zero-dependency live streaming subtitle translator for **mpv**. It ex

## 星数曲线

```mermaid
xychart-beta
    title "salem-m87/mpv-live-subtrans 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d198c242e1af` · [字段定义](../../DATASET.md)*
