# hashintel/hash

⭐ 1,703 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/hashintel/hash) · [官网](https://hash.dev) · 组织维护

**自建知识图谱与流程模拟的多租户数据库平台**

HASH 是一个开源 monorepo，包含其数据库平台的应用服务、Block Protocol 区块、部署脚本与测试。平台将原始信息整合为知识与流程图，支持双时态记录（事件发生时间与得知时间分别存储），提供可视化实体与类型管理界面，供非技术用户浏览。自主 agent 可被部署来增长、校验和维护数据库。使用方式包括 hash.ai 托管账号、本地源码运行（Docker 基础设施 + Rust 编译图层）以及自托管云部署。AI 功能需另配 API key，非必需。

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

- 双时态支持：分别记录事件发生时间与得知时间
- 自主 agent 可部署用于增长、校验与维护数据库
- 提供托管（hash.ai）、本地运行与自托管三种部署路径
- 非技术用户可可视化浏览与管理实体和类型

## 适用场景

- 整合多来源数据构建知识图谱作为事实来源
- 通过 agent 自动采集并结构化公开互联网信息
- 自托管部署用于高可信决策支持平台
- 开发 Block Protocol 区块与集成库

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
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 1691 --> 1704
    line [1692, 1693, 1695, 1696, 1698, 1699, 1701, 1703, 1702, 1703, 1703]
```

2026-11-24 1,692 → 2026-12-23 1,703（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `10a70cafa9d9` · [字段定义](../../DATASET.md)*
