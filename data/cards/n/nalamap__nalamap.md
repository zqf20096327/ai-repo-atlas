# nalamap/nalamap

⭐ 20 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nalamap/nalamap) · [官网](http://www.nalamap.org/) · 组织维护

**用自然语言创建网络地图并分析地理空间数据的开源平台**

NaLaMap 是开源 Web 应用，由 Python FastAPI 后端与 Next.js 前端组成，让用户通过自然语言上传/展示矢量数据、进行 OSM 与 GeoNames 地理编码、接入开放数据门户或自有数据库，并执行缓冲区、质心、交集等自动地理处理。AI agent（基于 LangChain/LangGraph）负责对话式数据检索、图层样式与地理处理任务，支持 MCP 工具扩展，每次消息限制 25 次 agent 模型调用。运行需 PostgreSQL/PostGIS 数据库，一次只能激活一个 LLM 提供商。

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

- 自然语言驱动的地理处理（缓冲区、质心、交集等）
- 多提供商 LLM 接入：OpenAI、Azure、Gemini、Mistral、DeepSeek、Anthropic、Moonshot、xAI，经 LLM_PROVIDER 单选切换
- OSM/GeoNames 地理编码与可选嵌入语义标签搜索（默认离线哈希嵌入）
- 实验性 MCP 集成以扩展 agent 外部工具

## 适用场景

- 上传矢量数据并用自然语言生成地图与样式
- 在开放数据门户中查找并集成地理数据
- 为无地理数据经验的用户创建可分享的 GIS-AI 应用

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
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-02 20 → 2027-01-01 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `888252591a16` · [字段定义](../../DATASET.md)*
