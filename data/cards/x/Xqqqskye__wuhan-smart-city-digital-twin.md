# Xqqqskye/wuhan-smart-city-digital-twin

⭐ 50 · Python · 推送 2026-12-21 · [GitHub](https://github.com/Xqqqskye/wuhan-smart-city-digital-twin) · 个人维护 · 中文 README

**武汉智慧出行的多智能体 3D 数字孪生平台**

面向武汉出行与城市空间探索的 WebGIS 3D 数字孪生加多智能体编排系统：1 个 Supervisor + 4 个领域专家 + 1 个共享质检智能体运行在统一 Python StateGraph 上，共享 5 表时空混合 RAG（1,184 条武汉真实实体）、SQLite 长期记忆、Streamable HTTP MCP Server、OpenTelemetry 追踪与 TDAD 自动化评测。行程规划含 Rubric 评分、Reflexion 重写与 HITL 人工确认；路线、限行、闭馆等核验由确定性算法执行。需配置 Mapbox、高德与 DashScope 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一单运行时 Supervisor StateGraph（1+4+1 多智能体，动态工具裁剪）
- 5 表时空混合 RAG：FTS5 BM25 + text-embedding-v3 向量 RRF 融合
- 标准 Streamable HTTP MCP Server（10 Tools / 9 Resources / 1 Prompt）
- OpenTelemetry 全链路追踪与 TDAD 评测、消融基准

## 适用场景

- 武汉出行路线规划与限行/闭馆核验
- 多日行程生成与行中延误重排
- 通过 MCP 接入武汉城市数据工具
- 基于真实路网的等时圈可达性分析

## 场景标签

`多智能体` `RAG` `Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L10: > **项目简介**：面向武汉市智慧出行与空间探索场景的 **WebGIS 3D 数字孪生 + 统一多智能体编排平台**。系统将 **1 个主管编排智能体 + 4 个均衡领域专家（出行决策 / 空间地图 / 城市知识 / 多日行程
> L14: - **统一单运行时多智能体状态图**：废弃“聊天薄壳 + 多日重服务”割裂结构，全部 4 个专家运行在同一 Python `StateGraph` + SQLite WAL Checkpointer 之上，支持单轮最多 2 个专

## 星数曲线

```mermaid
xychart-beta
    title "Xqqqskye/wuhan-smart-city-digital-twin 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-12-21 50 → 2026-12-22 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c2f2ef620819` · [字段定义](../../DATASET.md)*
