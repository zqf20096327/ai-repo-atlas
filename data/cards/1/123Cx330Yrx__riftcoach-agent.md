# 123Cx330Yrx/riftcoach-agent

⭐ 86 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/123Cx330Yrx/riftcoach-agent) · 个人维护 · 中文 README

**为英雄联盟玩家生成质量门控赛后复盘报告的 Agent 引擎**

基于 Riot 公开赛后对局与 Timeline 数据的 Python 复盘 Agent 后端，采用"程序计算事实、RAG 提供依据、LLM 组织表达、独立评测控制发布"的分工架构：MatchAnalyzer 纯函数计算 KDA/经济/时间线，混合 RAG（BM25+向量基线+RRF）检索知识库，ReviewHarness 状态机独占发布权并拦截编造引用。提供零 API Key 的离线验证路径，也可填入 Riot 开发者 Key 与智谱 GLM Key 生成真实战绩复盘；支持双向 MCP（stdio Server 可被 Cursor/Claude Desktop 调用）与 FastAPI+PostgreSQL 异步控制面。当前分支未做多用户鉴权，不作公网 SaaS 开放。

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

- 确定性统计核心计算比赛事实，缺失数据显式标记而非补零
- ReviewHarness 状态机独占发布权，产物以 SHA-256 存证不可覆盖
- 轻量父子块混合 RAG（BM25+RRF）带独立保留集防污染门禁
- 双向标准 MCP：stdio Server 可被官方 MCP Client / Cursor / Claude Desktop 调用

## 适用场景

- 赛后查看自己排位对局的确定性指标与复盘建议
- 以零 API Key 离线方式验证 Agent 引擎与评测门禁
- 将本引擎作为 MCP Server 接入 Cursor 或 Claude Desktop

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: **基于公开赛后数据的质量门控 Python 复盘 Agent 引擎**
> L26: RiftCoach 从零演进出一套**可独立验证、可离线复现、全流程留痕**的 Python Agent 后端引擎，覆盖从确定性事实统计、轻量混合 RAG、双向标准 MCP、YAML 配置驱动 Skill、异步持久控制面到独立评测
> L116: 如果你有外服账号（韩服/日服/美服/台服等 Riot 公开接口支持区服），复制 `.env.example` 为 `.env`，填入免费的 **Riot 开发者 API Key**（在 `developer.riotgames.

## 星数曲线

```mermaid
xychart-beta
    title "123Cx330Yrx/riftcoach-agent 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 85 --> 100
    line [99, 98, 88, 86, 86]
```

2026-11-22 99 → 2026-12-21 86（-13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1d17b897ef0e` · [字段定义](../../DATASET.md)*
