# import-ai/omnibox

⭐ 1,585 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/import-ai/omnibox) · [官网](https://www.omnibox.pro/en/) · 组织维护 · 中文 README

**自托管 AI 知识库：收集网页/PDF/视频并支持引用问答**

OmniBox 是一个开源 AI 知识库与自托管第二大脑：通过浏览器扩展保存网页全文、选区与公开帖子，集中管理网页、视频、PDF 与笔记，提供向量检索与带来源引用的 RAG 问答、AI 摘要、Markdown 编辑（公式、思维导图、流程图、甘特图等）。后端为 NestJS，RAG/向量索引服务为 Python，经 Docker Compose 编排部署；也可使用 omnibox.pro 托管云服务。提供 Web/PWA、浏览器扩展与移动客户端，开源版含 Open API 与多租户空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网页剪辑与稍后读：Chrome/Edge/Firefox/Safari 扩展保存全文与选区
- 基于知识库的向量检索与带来源引用的 RAG 问答，支持 OpenAI 兼容 API 或 Ollama 离线
- Markdown 编辑与渲染：公式、思维导图、流程图、时序图、甘特图、乐谱
- 仓库经 Docker Compose 与 Git 子模块协调 web/backend/wizard/浏览器扩展四个子项目

## 适用场景

- 自托管个人知识库，把网页、PDF、视频和笔记集中到一个可问答的地方
- 保存长文后让 AI 带引用地总结和回答问题
- 团队共享文档/文件夹/agent 并做权限管理

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: **OmniBox** is an open-source AI knowledge base and self-hosted second brain. Collect web pages, videos, PDFs, and n
> L22: |**AI Summary & Citation Q&A (RAG)**|Vector search and AI Q&A grounded in your knowledge base and the web, with sou

## 星数曲线

```mermaid
xychart-beta
    title "import-ai/omnibox 星数(近 19 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1547 --> 1588
    line [1550, 1552, 1556, 1555, 1556, 1558, 1561, 1564, 1565, 1566, 1568, 1569, 1572, 1574, 1575, 1577, 1578, 1585, 1585]
```

2026-11-12 1,550 → 2026-12-11 1,585（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `7ecbb9a1a778` · [字段定义](../../DATASET.md)*
