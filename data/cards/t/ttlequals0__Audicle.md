# ttlequals0/Audicle

⭐ 110 · Python · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/ttlequals0/Audicle) · 个人维护

**自托管服务：把收藏文章转成个人播客订阅源**

Self-hosted Podcasting 2.0 服务，将粘贴的 URL 或上传的文档（PDF/DOCX/EPUB/Markdown/HTML/图片，含扫描件）转换为播客单集，输出克隆语音朗读、章节、封面、LLM 撰写的内容摘要与 WebVTT 字幕；EPUB/PDF 可按章节拆分。生成标准 RSS 源，可在常规播客客户端订阅。需 Docker 与 docker-compose 部署，启动后经 Settings UI 配置 LLM provider、管理员密码与参考音色；无 GPU 时可在 CPU（含 Apple Silicon）运行，速度较慢。TTS 引擎为 Chatterbox，输出带不可听水印。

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

- 文档转播客单集：克隆语音朗读、章节、封面、摘要与 WebVTT 字幕
- 标准 RSS 播客源，可在 Pocket Casts/Overcast/Apple Podcasts 订阅
- TTS 用 Chatterbox，提供独立 GPU 容器，也支持 CPU-only 部署
- 提供 REST API 与单集 webhooks，前端为可安装的 PWA

## 适用场景

- 把阅读清单变成可在播客客户端收听的音频节目
- 用自己的声音朗读保存的文章与书籍章节
- 自托管环境下保持阅读记录隐私，音频归自己掌控

## 场景标签

`语音合成` `文档解析` · 领域:内容生成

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `b157d188659b` · [字段定义](../../DATASET.md)*
