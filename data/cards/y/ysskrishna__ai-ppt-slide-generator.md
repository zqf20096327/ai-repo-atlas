# ysskrishna/ai-ppt-slide-generator

⭐ 21 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ysskrishna/ai-ppt-slide-generator) · 个人维护

**开发者可程序化生成 PPTX 的 FastAPI 后端，用 Gemini 产出幻灯片内容**

后端 API 服务，通过 Google Gemini 从主题与页数生成幻灯片内容，或接受用户自定义内容；支持设置字体、字色与背景色，基于 python-pptx 生成可下载的 .pptx 文件。技术栈为 FastAPI + PostgreSQL（存储演示文稿与配置），提供 Docker Compose 与本地 pip 两种运行方式，暴露创建、配置、查询与下载四个 REST 端点。运行需自备 Gemini API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从主题与页数经 Google Gemini 自动生成幻灯片内容
- POST 配置端点设置字体、字色、背景色
- python-pptx 生成 .pptx 并提供下载端点
- Docker Compose 与本地 pip 两种部署方式

## 适用场景

- 给应用加一个按主题出 PPT 的 API
- 程序化批量定制字体与配色并导出 PPTX
- 自建幻灯片生成服务接入自有内容管线

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L12: PPT Generator is a backend API service that generates PowerPoint presentations (PPTX) using AI (Google Gemini) or c
> L17: - **AI-powered slide generation**: Generate slide content automatically from a topic and slide count using Google G
> L25: - **AI Integration**: Google Gemini for content generation

## 星数曲线

```mermaid
xychart-beta
    title "ysskrishna/ai-ppt-slide-generator 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-12-04 20 → 2027-01-02 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3a537707b137` · [字段定义](../../DATASET.md)*
