# Nikhil-creat/dictionary

⭐ 4 · JavaScript · MIT · 推送 2026-11-17 · [GitHub](https://github.com/Nikhil-creat/dictionary) · [官网](https://nikhil-creat.github.io/dictionary/) · 个人维护

**面向多语学习者的多模态词典：AI 释义、词源与姓名含义**

一个多模态词典项目：提供英文释义、IPA、词源及 10 种语言/文字中的姓名含义，配合基于 agent 管线与混合 RAG 的 AI 问答、端侧 OCR、闪卡，以及 Groq 与 Gemini 互为备选的 LexiBot 聊天机器人。前端为无框架静态多页站点，由 build.mjs 生成并部署到 Vercel；后端为可选的 FastAPI 网关，通过 Docker Compose 运行 Redis、Postgres、Qdrant 等组件。AI 回答经 grounding 校验器标注，无法证实的输出标记为 unverified。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四 agent 管线 + 混合 RAG 的词典问答
- Groq 优先、Gemini 限流/错误时故障转移的聊天服务
- Tesseract 端侧 OCR 与 EfficientNet-B0 物体识别
- 10 种语言/文字的姓名含义数据与自动页面生成

## 适用场景

- 查询单词释义、IPA 与词源
- 查询姓名在 10 种语言中的含义
- 用闪卡复习生词
- 自部署 FastAPI 后端承载 AI 查询

## 场景标签

`聊天机器人` `RAG` `OCR` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L3: An intelligent multi-modal dictionary: English definitions, IPA, etymology, **personal-name meanings in ten language
> L7: * **Back end (optional)** — FastAPI gateway, agent pipeline, hybrid retrieval, vision service, Redis, Postgres, Qdra
> L140: The repo ships Vercel functions in `api/` (`/api/health`, `/api/chat`, `/api/agents/word`, `/api/agents/name`). Th

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/dictionary 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-08 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `e2bd95be2439` · [字段定义](../../DATASET.md)*
