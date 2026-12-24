# spider-hand/tokyo-land-price-rag

⭐ 18 · Vue · MIT · 推送 2026-11-09 · [GitHub](https://github.com/spider-hand/tokyo-land-price-rag) · 个人维护

**交互式地图上检索问答东京地价的 RAG 应用**

结合交互式地图与 RAG 的东京地价探索应用：后端 Django、前端 Vue，地价数据存入 Qdrant 向量库并用 OpenAI API 生成嵌入，用户以自然语言提问（如哪里的地价最高），在地图上查看结果。部署依赖 Docker Compose 与 uv，运行前需准备 OpenAI 与 Mapbox 的 API key，初始化 Qdrant 集合时调用 OpenAI API 产生费用。数据来自日本国土交通省地价公示与行政地区数据。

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

- 基于 Qdrant 向量检索 + OpenAI API 的地价问答
- Vue + Maplibre/Mapbox 交互式地图展示
- docker compose 一键启动全部服务
- 数据源自日本国土交通省公开地价数据

## 适用场景

- 查询东京哪些区域地价最高
- 寻找涩谷附近适合居住的区域
- 在地图上直观浏览地价分布

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: A Retrieval-Augmented Generation (RAG) application for exploring Tokyo land prices using an interactive map
> L53: - LLM: OpenAI API
> L54: - Vector Search DB: Qdrant

## 星数曲线

```mermaid
xychart-beta
    title "spider-hand/tokyo-land-price-rag 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-25 18 → 2026-12-24 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `41f79f544b13` · [字段定义](../../DATASET.md)*
