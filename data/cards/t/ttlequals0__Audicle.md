# ttlequals0/Audicle

⭐ 110 · Python · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/ttlequals0/Audicle) · 个人维护

**自托管服务：把保存的文章转成个人播客订阅源**

自托管的 Podcasting 2.0 服务：粘贴 URL 或上传文档（PDF 含扫描件、DOCX、EPUB、Markdown、文本、HTML、图片），生成带克隆语音旁白、章节、封面、LLM 撰写的单集简介和 WebVTT 字幕的播客单集；EPUB 和 PDF 书籍可按章拆分为多集。输出为标准 RSS 播客源，可用 Pocket Casts、Overcast 或 Apple Podcasts 订阅。架构为 FastAPI 后端 + SQLite + Chatterbox TTS 容器，支持 CPU 运行（含 Apple Silicon），GPU 仅加速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 克隆语音旁白 + 章节 + 封面 + LLM 简介的完整单集生成管线
- 支持多格式输入，EPUB/PDF 按章拆分为多集
- 输出标准 RSS 播客源，任意 podcatcher 可订阅
- 无 GPU 可在 CPU（含 Apple Silicon）运行

## 适用场景

- 把个人阅读清单转成通勤时听的播客
- 用自己的声音或有授权的声音生成有声内容
- 自托管保持阅读记录与音频私有

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: Self-hosted Podcasting 2.0 service that turns saved articles into a personal podcast feed.
> L7: Paste a URL or upload a document (PDF including scanned, DOCX, EPUB, Markdown, text, HTML, or an image), wait a few 
> L22: That's what this is. No GPU? It runs on CPU too (including Apple Silicon), just slower.

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/Audicle 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 98 --> 111
    line [101, 102, 103, 104, 99, 104, 106, 109, 110, 110]
```

2026-10-27 101 → 2026-11-29 110（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `50848920aae3` · [字段定义](../../DATASET.md)*
