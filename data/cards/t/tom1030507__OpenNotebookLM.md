# tom1030507/OpenNotebookLM

⭐ 148 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tom1030507/OpenNotebookLM) · 个人维护

**自托管的 NotebookLM 替代品：导入资料并基于出处回答**

由 FastAPI 后端、Next.js 前端、SQLite 存储组成的自托管知识问答应用：导入 PDF、网页、YouTube 等来源，在本地 SQLite 上做稠密向量加 BM25 的混合检索，生成带行内引用的回答并可核查原文段落。LLM 可选 Claude、任意 OpenAI 兼容服务或本地模型（Ollama），LLM_MODE=none 时退化为纯抽取式返回片段。通过 Docker Compose 部署，首次运行需联网下载模型，支持多用户账户与项目共享权限。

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

- 混合稠密向量 + BM25 检索，回答带行内引用并可跳转原文段落
- 来源支持文档、图片 OCR、音频本地 Whisper 转写、YouTube、Obsidian、Git 仓库
- Studio 生成带引用的报告、思维导图、双人音频概述、旁白幻灯片、闪卡与测验
- LLM 模式可切换 Claude / OpenAI 兼容 / 本地 Ollama / 无 LLM 抽取回退

## 适用场景

- 私有部署一个可核查出处的资料问答与笔记工具
- 把论文、网页、视频转写整理成报告、思维导图和幻灯片
- 生成闪卡和测验做阅读复习
- 在无 API key 环境下用抽取式检索浏览资料

## 场景标签

`知识库管理` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5:  A self-hosted alternative to Google NotebookLM.
> L113: |**Collect sources**|Upload documents, images, or audio; import web pages, PDF URLs, YouTube videos or playlists, 
> L121: |**Choose your model**|Use Claude, OpenAI, another OpenAI-compatible provider, or a local server such as Ollama. S

## 星数曲线

```mermaid
xychart-beta
    title "tom1030507/OpenNotebookLM 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 129 --> 149
    line [130, 131, 133, 134, 135, 136, 138, 139, 141, 142, 146, 147, 148, 148]
```

2026-11-26 130 → 2026-12-25 148（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `64eac798eb31` · [字段定义](../../DATASET.md)*
