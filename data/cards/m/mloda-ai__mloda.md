# mloda-ai/mloda

⭐ 106 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/mloda-ai/mloda) · [官网](https://mloda.ai) · 组织维护

**AI agent 与数据源之间的插件化数据访问层**

mloda 是一个位于 AI agent 与数据源之间的开源数据层：agent 按名称请求数据特征（如 income__sum_aggr），mloda 通过预先由团队验证的 FeatureGroup 逻辑读取并转换数据，每次运行附带可追溯、可审计的数据链路，全部运行在用户自己的基础设施上。一切皆插件，分 FeatureGroup（数据源/操作）、ComputeFramework（运行引擎）、Extender（日志/审计/访问控制）三类；无法生成请求特征时明确报错而非猜测。提供 PyPI 安装、uvx demo 及 MCP 服务器（默认 plan 模式，需显式切换 execute 模式）。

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

- 按特征名称请求即获取数据及其完整数据链路（trace）
- 插件化架构：FeatureGroup / ComputeFramework / Extender 三类
- MCP 服务器接入 AI 助手，默认 plan 模式、显式切换 execute
- 同一访问逻辑可被多个 agent、报告和笔记本共享

## 适用场景

- 让 agent 从多个数据源按名称获取数据而不临时写 SQL
- 需要每次数据访问结果可追溯、可审计的团队
- 多个 agent 或应用共享同一套经过验证的数据访问逻辑

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L5: mloda is an open-source, deterministic data layer between your AI agents and your data sources. Instead of writing S
> L44: pip install "mloda[mcp]"           # Install the MCP extra
> L59: The MCP server starts in plan mode: your agent can find features and plan requests, but nothing runs until you set

## 星数曲线

```mermaid
xychart-beta
    title "mloda-ai/mloda 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-10", "2026-12-12", "2026-12-22", "2026-12-24"]
    y-axis "stars" 100 --> 107
    line [101, 102, 103, 104, 105, 106, 106]
```

2026-11-25 101 → 2026-12-24 106（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a08e349e8584` · [字段定义](../../DATASET.md)*
