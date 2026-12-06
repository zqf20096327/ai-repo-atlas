# Liu-Bot24/liusheng-subtitles

⭐ 65 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Liu-Bot24/liusheng-subtitles) · [官网](https://blog.liu-qi.cn/tools) · 个人维护 · 中文 README

**为网页流媒体视频生成并翻译字幕的 Chrome 扩展**

流声字幕是一款 Chrome 扩展，自动发现网页中的视频来源，通过语音识别生成原文字幕，再用 LLM 翻译为目标语言，支持原文/译文/双语三种显示与网页浮层字幕。可逐条编辑译文、校正时间轴，导入 SRT/VTT/ASS/JSON，导出 SRT，并本地缓存字幕。识别服务与翻译接口由用户自行配置，API 密钥保存在本机浏览器，不上传至开发者服务器。可从 Chrome Web Store 安装或加载源码目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动发现网页视频来源，生成原文、译文或双语字幕
- 支持 OpenAI Whisper、Groq Whisper、xAI Grok、Fun-ASR 与自定义识别接口
- 支持 OpenAI-compatible、Anthropic-compatible 等 LLM 翻译接口
- 内置 FFmpeg（ffmpeg.wasm）处理音频，支持导入导出 SRT/VTT 等格式

## 适用场景

- 给没有字幕的流媒体视频生成字幕
- 把外语课程、访谈、动漫翻译成中文观看
- 为直播回放生成并导出 SRT 字幕文件

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: 流声字幕是一款 Chrome 扩展，用来给网页视频生成字幕并翻译。适合没有字幕、字幕缺失，或需要把外语内容翻译成所选目标语言的流媒体影视、动漫、课程、访谈和直播回放。
> L36: - 支持 OpenAI Whisper、Groq Whisper、xAI Grok、Fun-ASR 和自定义识别接口。
> L37: - 支持 OpenAI-compatible、Anthropic-compatible 等 LLM 翻译接口。

## 星数曲线

```mermaid
xychart-beta
    title "Liu-Bot24/liusheng-subtitles 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-25", "2026-11-30", "2026-12-06"]
    y-axis "stars" 59 --> 66
    line [60, 63, 64, 65, 65]
```

2026-11-06 60 → 2026-12-06 65（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `44e6ace26023` · [字段定义](../../DATASET.md)*
