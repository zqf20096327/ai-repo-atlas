# tom1030507/OpenNotebookLM

⭐ 147 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/tom1030507/OpenNotebookLM) · 个人维护

**自托管 NotebookLM 替代品：多源导入+带引用问答**

自托管的资料问答工作台：导入 PDF、网页、YouTube、音频、Obsidian 仓库等来源，本地 SQLite 存储，混合稠密向量+BM25 检索后生成带行内引用的回答，可点击引用回溯原文段落；不支持引用会被标记待复核。FastAPI 后端加 Next.js 前端，Docker Compose 一键部署；LLM 可选 Claude、任意 OpenAI 兼容服务或本机 Ollama，也支持无 LLM 的纯抽取模式。音频转写、OCR、语音合成均在本地运行。上传默认限 50MB/文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合稠密向量+BM25 检索，回答带可回溯原文的行内引用
- 支持 Claude、OpenAI 兼容 API 与本地 Ollama 三类模型接入
- Studio 生成双主持人音频概览、思维导图、带引用的报告与幻灯片
- 本地 Whisper 音频转写与 OCR，数据留在自托管服务器

## 适用场景

- 自托管管理个人论文与文档，问答时核验引用出处
- 把 YouTube 视频或网页转成笔记、抽认卡和测验
- 团队内共享项目并按 viewer/editor 权限协作

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5:  A self-hosted alternative to Google NotebookLM.
> L113: |**Collect sources**|Upload documents, images, or audio; import web pages, PDF URLs, YouTube videos or playlists, 
> L121: |**Choose your model**|Use Claude, OpenAI, another OpenAI-compatible provider, or a local server such as Ollama. S

## 星数曲线

```mermaid
xychart-beta
    title "tom1030507/OpenNotebookLM 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-23"]
    y-axis "stars" 127 --> 148
    line [128, 130, 131, 133, 134, 135, 136, 138, 139, 141, 142, 146, 147, 147]
```

2026-11-24 128 → 2026-12-23 147（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `c34f92a341a6` · [字段定义](../../DATASET.md)*
