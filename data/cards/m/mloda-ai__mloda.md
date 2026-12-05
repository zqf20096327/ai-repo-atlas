# mloda-ai/mloda

⭐ 103 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/mloda-ai/mloda) · [官网](https://mloda.ai) · 组织维护

**AI agent 与数据源之间的插件化数据访问层**

mloda 是一个开源数据层，位于 AI agent 与数据源之间：agent 按名称请求所需特征（feature），mloda 读取并转换数据，逻辑由团队预先验证，每次运行生成可审计的数据追溯，全部部署在用户自己的基础设施上。一切以插件形式组织，分三类：FeatureGroup（数据源/操作）、ComputeFramework（运行引擎）、Extender（日志、审计、访问控制等外围行为）。提供 MCP server（默认 plan 模式），并声明无法产出某特征时会停止并说明原因。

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

- 插件化架构：FeatureGroup / ComputeFramework / Extender 三类插件
- 按名称请求特征并附带数据追溯（trace），每次运行可审计
- 提供 MCP server，默认 plan 模式、需显式切换到 execute 才运行
- 附 Agent Skills 供编码 agent 安装使用

## 适用场景

- 多个 agent 需要从多个数据源读取数据且共享同一套逻辑
- 要求每次数据访问结果可追溯、可审计
- 通过 Claude Code 等 MCP 客户端让 agent 查找并请求特征

## 场景标签

 · 领域:数据工程/LLM 基础设施

## 证据(README 行号)

> L5: mloda is an open-source, deterministic data layer between your AI agents and your data sources. Instead of writing S
> L70: Everything in mloda is a plugin, and every plugin is one of three kinds:
> L39: ### Connect your AI assistant via MCP

## 星数曲线

```mermaid
xychart-beta
    title "mloda-ai/mloda 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-26", "2026-11-27", "2026-12-05"]
    y-axis "stars" 95 --> 104
    line [99, 96, 100, 101, 102, 103, 103]
```

2026-11-02 99 → 2026-12-05 103（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `22442641b967` · [字段定义](../../DATASET.md)*
