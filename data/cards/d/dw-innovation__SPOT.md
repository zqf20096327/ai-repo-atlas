# dw-innovation/SPOT

⭐ 70 · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/dw-innovation/SPOT) · [官网](https://www.findthatspot.io) · 组织维护

**用自然语言搜索 OpenStreetMap 数据的地理定位工具**

SPOT 将用户的自然语言地点描述转换为对 OpenStreetMap 数据的结构化地理空间查询，在交互式地图前端展示匹配结果，无需代码或 OSM 标签知识。架构由多个 Docker 模块组成：前端（Next.js + Leaflet）、NLP API（自然语言→YAML→OSM 标签，使用微调的 Mistral/LLaMA3）、基于 Elasticsearch 的标签检索、本地 OSM 数据库空间查询，以及训练数据生成与微调脚本。AGPLv3 许可，由 Deutsche Welle 项目维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言到结构化地理空间搜索的转换管线（NL→YAML→OSM 标签）
- 微调的开源 LLM（Mistral、LLaMA3）解析场景描述
- Elasticsearch 实现的 OSM 标签语义打包与短语映射
- Docker Compose 编排的多模块架构，各模块可独立运行

## 适用场景

- 用一句描述地点找到对应地图位置，无需懂 OSM 标签体系
- 地图绘制者检查与补充 OSM 标签包（tag bundles）
- 记者或研究者按自然语言条件检索地理空间数据

## 场景标签

`微调` `语义搜索` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L6: SPOT is an open-source tool that lets you search the world using natural language. It turns user queries into geospa
> L14: - 🧠 Fine-tuned open LLMs (Mistral, LLaMA3) interpret scene descriptions
> L69: |`central-nlp-api`|Converts NL → YAML → OSM tags|

## 星数曲线

```mermaid
xychart-beta
    title "dw-innovation/SPOT 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-11", "2026-11-16", "2026-12-04", "2026-12-06"]
    y-axis "stars" 66 --> 71
    line [67, 68, 69, 70, 70]
```

2026-11-06 67 → 2026-12-06 70（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `fb2447bee05e` · [字段定义](../../DATASET.md)*
