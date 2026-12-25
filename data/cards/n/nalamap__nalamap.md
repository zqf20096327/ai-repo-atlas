# nalamap/nalamap

⭐ 20 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nalamap/nalamap) · [官网](http://www.nalamap.org/) · 个人维护

**用自然语言创建 Web 地图并分析地理空间数据的开源平台**

NaLaMap 是一个开源 Web 平台，用户通过自然语言与 AI agent 交互来完成地理空间任务：上传并展示矢量数据、基于 OSM/GeoNames 的地名编码、从开放数据门户或自有数据库检索并集成数据、以自然语言执行地理处理（缓冲区、质心、交集等）、AI 辅助地图与图层样式设置。后端为 Python FastAPI + LangChain/LangGraph，前端为 Next.js + Leaflet，需 PostgreSQL/PostGIS 数据库。每次消息限制 25 次 agent 模型调用，实验性支持 MCP 扩展 agent 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 LLM 提供商接入：OpenAI、Azure OpenAI、Google Gemini、Mistral、DeepSeek、Anthropic、Moonshot、xAI
- 自然语言驱动的自动地理处理（buffer、centroids、intersections）
- 实验性 MCP 集成扩展 AI agent 外部工具
- 可为无地理数据专长的用户创建并分享 GIS-AI 应用

## 适用场景

- 上传矢量数据后用自然语言让 AI 生成地图与图层样式
- 通过对话从开放数据门户查找并集成地理数据
- 用自然语言执行缓冲区、交集等地理处理操作
- 为没有地理数据背景的同事搭建定制化地图应用

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: NaLaMap is an open-source platform that helps users find and analyze geospatial data in a natural way. It combines m
> L10: * Chat with AI-agent to retrieve information on data content and quality.
> L15: * Automated Geoprocessing using natural language (e.g buffer, centroids, intersections).

## 星数曲线

```mermaid
xychart-beta
    title "nalamap/nalamap 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `becb4012fb6b` · [字段定义](../../DATASET.md)*
