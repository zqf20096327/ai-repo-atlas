# suonian/vidknot

⭐ 34 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/suonian/vidknot) · 个人维护 · 中文 README

**从 11+ 自媒体平台视频生成结构化笔记并同步知识库的工具**

VidkNot 是视频知识提取工具：输入视频 URL 后下载音频，用 SiliconFlow SenseVoice 与本地 faster-whisper 双 ASR 转写并交叉校正，生成含主题、要点、引用、术语与带时间戳转写的 Markdown 笔记，可保存到 Obsidian、飞书、Notion、语雀。提供 CLI、Python API、FastAPI 服务与 MCP 四种使用方式，支持两段式 Agent 契约（采集素材包与成稿落库分离）。运行需 FFmpeg，转写与笔记生成需配置 API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个平台视频解析，抖音四层 fallback，yt-dlp Generic 兜底
- 双 ASR 交叉校验：SiliconFlow SenseVoice + 本地 faster-whisper
- 支持 CLI / Python API / FastAPI / MCP，面向 Agent 的两段式契约
- 多端保存：Obsidian、飞书、Notion、语雀或仅输出 Markdown

## 适用场景

- 把课程、访谈、播客视频整理成可检索的文字笔记
- 将短视频平台内容沉淀到个人知识库
- 给 Agent / MCP 客户端提供视频转笔记工具
- 对转写结果做双 ASR 校验以减少专有名词误识别

## 场景标签

`知识库管理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L1: # VidkNot
> L90: |双 ASR 转写|SiliconFlow SenseVoice + 本地 faster-whisper，默认启用交叉校正|
> L151: |**MCP**|接入 AI Agent（如 Claude、Codex）|`python -m vidknot --mcp`|

## 星数曲线

```mermaid
xychart-beta
    title "suonian/vidknot 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-23", "2026-11-27", "2026-12-06", "2026-12-08"]
    y-axis "stars" 32 --> 35
    line [33, 34, 33, 34, 34]
```

2026-11-08 33 → 2026-12-08 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4e7eefe87b9a` · [字段定义](../../DATASET.md)*
