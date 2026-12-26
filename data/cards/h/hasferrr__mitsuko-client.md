# hasferrr/mitsuko-client

⭐ 11 · TypeScript · AGPL-3.0 · 推送 2026-11-12 · [GitHub](https://github.com/hasferrr/mitsuko-client) · [官网](https://www.mitsuko.app) · 个人维护

**面向视频本地化者的 AI 字幕翻译与音频转录前端**

Mitsuko 的前端客户端（另有独立后端仓库），与后端配合提供字幕翻译和音频转录功能：支持 SRT/ASS/VTT 格式翻译并保留样式与时间轴、100+ 语言、从往集字幕提取角色关系与剧情上下文以保持系列一致性、批量翻译带队列管理与 ZIP 导出、音频转录支持多种格式并实时流式输出。技术栈为 Next.js/React/TypeScript，用 Bun 运行，数据持久化用 IndexedDB，认证用 Supabase。安装需先克隆并运行后端仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SRT/ASS/VTT 字幕翻译，保留样式与时间轴，100+ 语言
- 从往集字幕提取角色关系、场景与剧情要素生成可复用上下文文档
- 批量翻译：拖拽上传、队列并发管理、ZIP 导出
- 音频转录支持 MP3/WAV/FLAC/AAC/OPUS 等格式，实时流式输出

## 适用场景

- 为动漫、影视视频翻译多语言字幕
- 从音频生成带时间轴的字幕
- 为剧集系列建立上下文文档以保持翻译一致性
- 批量处理多集字幕文件并统一导出

## 场景标签

`AI 写作` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L10: **Mitsuko** is an AI-powered subtitle translation and audio transcription system that provides high-quality, contex
> L27: - **Custom model integration** (OpenAI-compatible APIs)
> L143: - **Framework**: Next.js 16 (App Router) with React 19

## 星数曲线

```mermaid
xychart-beta
    title "hasferrr/mitsuko-client 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-23", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-16 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0f0df6640056` · [字段定义](../../DATASET.md)*
