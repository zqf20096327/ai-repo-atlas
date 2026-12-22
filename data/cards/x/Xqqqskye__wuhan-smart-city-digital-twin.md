# Xqqqskye/wuhan-smart-city-digital-twin

⭐ 50 · Python · 推送 2026-12-21 · [GitHub](https://github.com/Xqqqskye/wuhan-smart-city-digital-twin) · 个人维护 · 中文 README

**武汉智慧出行 3D 数字孪生多智能体问答平台**

面向武汉市智慧出行与空间探索场景的 Web 应用：Vue 3 + Mapbox 3D 前端、Node.js 边缘网关与统一 Python Supervisor StateGraph 后端，编排 1 主管 + 4 领域专家 + 1 质检反思智能体。核心机制包括 5 表 SQLite 时空混合 RAG（1,184 条真实武汉实体，FTS5 BM25 + 向量 RRF 融合）、临时/稳定分层记忆、Rubric 评分与 Reflexion 重写、接地护栏、高德实时 TMC/天气数据源、Streamable HTTP MCP 服务端与 OpenTelemetry 追踪。需配置 Mapbox、高德、DashScope 三个密钥方可运行。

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

- 1+4+1 多智能体统一 StateGraph 编排，单轮最多协同 2 个专家并动态裁剪工具集
- 5 表时空混合 RAG：FTS5 BM25 + 向量相似度 RRF 融合与来源重排
- 5 维 Rubric 质检 + 1 轮 Reflexion，仅分数严格提升时采纳重写
- Streamable HTTP MCP 服务端（10 Tools / 9 Resources / 1 Prompt）与 OpenTelemetry 成本报表

## 适用场景

- 查询武汉景点票价、闭馆、预约等本地事实并规划出行
- 获取真实路线走廊缓冲区与 N 分钟等时圈可达性分析
- 多日行程规划中人工确认、换点与延误重排
- 将武汉城市数据工具通过 MCP 接入其他 agent 框架

## 场景标签

`多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L10: > **一句话定位**：面向武汉市智慧出行与空间探索场景的 **WebGIS 3D 数字孪生 + 统一多智能体编排平台**。
> L11: > 系统将 **1 个主管编排智能体 + 4 个均衡领域专家 + 1 个共享质检反思智能体** 收口到同一套自研持久化 Python `StateGraph` 运行时，共享 **5 表时空混合 RAG（1,184 条真实武汉实体）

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6274ed1a0bad` · [字段定义](../../DATASET.md)*
