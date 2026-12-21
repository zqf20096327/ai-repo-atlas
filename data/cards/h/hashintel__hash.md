# hashintel/hash

⭐ 1,703 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/hashintel/hash) · [官网](https://hash.dev) · 组织维护

**面向企业与开发者的自建知识图谱与流程模拟数据库平台**

HASH 是一个多租户的开源数据库平台，将原始信息整合为知识图谱与流程图（graph-backed world models），支持双时态（bitemporality）记录与查询。用户（含非技术用户）可可视化浏览和管理实体与类型 schema；可部署自主 agent 从公开互联网及私有数据源采集、校验、维护数据。提供三种使用方式：hash.ai 托管账号、本地源码运行（Rust 图层编译 + 容器化基础设施）、自托管云部署。AI 相关功能需配置真实 API key，其余功能可用占位值运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自建（self-building）知识图谱数据库，支持双时态记录与查询
- 支持部署自主 agent 增长、校验和维护数据库
- 非技术用户可可视化浏览与管理实体和 schema 类型
- 提供托管（hash.ai）、本地源码、自托管三种运行方式

## 适用场景

- 将多来源数据整合为标准化语义的知识图谱
- 用 agent 自动化采集和结构化公开互联网信息
- 以图为基础支撑流程自动化与决策支持
- 自托管部署企业级数据源管理平台

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L11: **HASH supports turning raw information into knowledge and process graphs, helping create graph-backed _world model
> L83: 4. Create a `.env.local` in the repository root. Real keys are only needed for AI features — dummy values work othe
> L102: 6. Start HASH. The simplest is to run everything natively (this compiles the graph from Rust, 10–20 min on a cold 

## 星数曲线

```mermaid
xychart-beta
    title "hashintel/hash 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 1691 --> 1704
    line [1692, 1693, 1695, 1696, 1698, 1699, 1701, 1703, 1702, 1703, 1703]
```

2026-11-22 1,692 → 2026-12-21 1,703（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b2ecec4750dc` · [字段定义](../../DATASET.md)*
