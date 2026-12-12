# Nikhil-creat/prismora

⭐ 4 · HTML · 推送 2026-11-03 · [GitHub](https://github.com/Nikhil-creat/prismora) · [官网](https://prismora-rouge.vercel.app) · 个人维护

**面向图像处理需求的 AI 图像分析编辑平台**

AI 图像智能平台：后端基于 FastAPI，采用 LangGraph 编排的 agent swarm 处理图像分析与编辑，结合 CLIP 与 Qdrant 实现视觉 RAG，助手接入 Groq 与 Gemini。支持生成 emoji、ASCII、braille、LaTeX 等形式的图像艺术渲染。本地运行需配置 .env 密钥并通过 Docker Compose 启动，站点运行于 3000 端口，API 文档在 8000 端口且需要 X-API-Key 头验证。部署指引见 docs/DEPLOY.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph agent swarm 进行图像分析与编辑
- CLIP + Qdrant 的视觉 RAG
- emoji/ASCII/braille/LaTeX 艺术渲染
- Groq + Gemini 助手

## 适用场景

- 用 agent 对图像进行分析和编辑转换
- 对图像库做视觉 RAG 检索
- 生成 ASCII/emoji 等字符艺术

## 场景标签

`RAG` `图像视频处理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L2: AI image intelligence platform: dot-matrix hero site, FastAPI backend, LangGraph agent swarm, CLIP + Qdrant RAG, Gro
> L3: Local: `cp .env.example .env`, add keys, `docker compose up --build` -> site :3000, API docs :8000/docs (header `X-A

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/prismora 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-12 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `be343d63a44f` · [字段定义](../../DATASET.md)*
