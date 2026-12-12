# hashintel/hash

⭐ 1,703 · TypeScript · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/hashintel/hash) · [官网](https://hash.dev) · 组织维护

**多租户自建知识图谱与仿真平台，供技术用户搭建图谱底座**

HASH 是一个开源 monorepo，提供多租户知识图谱数据库：将原始信息整合为实体（数据）与类型（schema），支持双时态记录（事件发生时间与知晓时间分开存储），可部署自治 agent 从公共互联网与私有数据源采集、校验、维护数据库。使用方式包括托管的 hash.ai 账号、本地运行（需 Docker、mise、Node/Rust 工具链，图谱层 Rust 编译冷启动 10–20 分钟，可改用容器镜像）及云自托管部署。AI 功能需配置 OpenAI/Anthropic 等 API 密钥，其他功能可用占位值运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自建知识图谱数据库，实体与 schema 可视化浏览管理，面向非技术用户开放
- 双时态支持：分别记录事件发生时间与知晓时间
- 可部署自治 agent 从公共互联网与私有源采集、校验、维护数据库
- 提供托管（hash.ai）、本地运行、云自托管三种途径

## 适用场景

- 整合公共互联网与私有数据源构建知识图谱
- 以图谱支撑流程自动化与决策
- 非技术用户可视化管理实体与类型

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L11: **HASH supports turning raw information into knowledge and process graphs, helping create graph-backed _world model
> L37: These instructions set up HASH for **working on the codebase** — the app services run natively with hot-reload agai

## 星数曲线

```mermaid
xychart-beta
    title "hashintel/hash 星数(近 10 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-12"]
    y-axis "stars" 1690 --> 1704
    line [1691, 1692, 1693, 1695, 1696, 1698, 1699, 1701, 1703, 1703]
```

2026-11-13 1,691 → 2026-12-12 1,703（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f65209f64b2d` · [字段定义](../../DATASET.md)*
