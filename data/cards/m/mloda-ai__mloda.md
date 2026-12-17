# mloda-ai/mloda

⭐ 105 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/mloda-ai/mloda) · [官网](https://mloda.ai) · 组织维护

**为 AI agent 提供可追溯、可审计数据访问的开源数据层**

mloda 是位于 AI agent 与数据源之间的开源数据层：agent 按名称请求所需特征，mloda 依据团队预先验证过的逻辑读取并转换数据，每次运行附带数据溯源。架构为全插件式，插件分三类——FeatureGroup（数据源或操作）、ComputeFramework（运行引擎）、Extender（日志/审计/访问门控等附加行为）。默认以 MCP 服务器形式接入编码 agent，提供 plan 模式，需切换 execute 模式才执行。Apache-2.0 许可，经 PyPI 分发，自建基础设施运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 按名称请求特征，mloda 规划并执行取数，附完整数据溯源
- 全插件架构：FeatureGroup / ComputeFramework / Extender 三类扩展点
- 通过 MCP 服务器接入 agent，默认 plan 模式、显式开启 execute 才执行
- 数据源统一接入点，多个 agent 与应用共享同一套已验证逻辑

## 适用场景

- 让 AI agent 从多个数据源按需取数而不用现写 SQL
- 要求每次数据读取可审计、可追踪的合规场景
- 多个 agent 或应用复用同一套数据访问与特征工程逻辑

## 场景标签

 · 领域:数据工程/AI 基础设施

## 证据(README 行号)

> L3:  Empower AI agents to access the data they actually need.
> L5: mloda is an open-source, deterministic data layer between your AI agents and your data sources. Instead of writing S
> L72:  A plugin is a FeatureGroup (a data source or an operation), a ComputeFramework (an engine to run on) or an Extende

## 星数曲线

```mermaid
xychart-beta
    title "mloda-ai/mloda 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-26", "2026-11-27", "2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 99 --> 106
    line [100, 101, 102, 103, 104, 105, 105]
```

2026-11-18 100 → 2026-12-17 105（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3efa2a9a6104` · [字段定义](../../DATASET.md)*
