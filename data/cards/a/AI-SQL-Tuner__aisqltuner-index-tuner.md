# AI-SQL-Tuner/aisqltuner-index-tuner

⭐ 13 · TSQL · MIT · 推送 2026-12-26 · [GitHub](https://github.com/AI-SQL-Tuner/aisqltuner-index-tuner) · [官网](https://aisqltuner.com) · 组织维护

**在 SQL Server 内运行的 AI 索引调优存储过程**

以 T-SQL 存储过程形式部署在用户数据库内：收集缺失索引、索引重叠、非 SARGable 谓词、Query Store 等诊断数据，发送到用户自有的 Azure OpenAI 部署，将建议（优先级、置信度、理由、脚本、大小估算）存入表，并在校验通过后按 CREATE 模式创建或删除索引，受变更控制与阈值约束。面向 DBA。需 SQL Server 2025 或对应 Azure/Fabric 数据库（依赖 sp_invoke_external_rest_endpoint），仅支持 OpenAI 模型，数据载荷含查询文本与部分列值，安装与卸载均通过 SQL 脚本完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单存储过程收集索引诊断并调用 Azure OpenAI 生成建议
- 可存表审查或在验证后安全应用（创建/删除索引，含变更控制）
- 支持按模式/表过滤、最低优先级与置信度阈值
- 可由 SQL Server Agent 定时调度

## 适用场景

- 为 SQL Server 数据库收集并生成索引优化建议
- 让 AI 建议经过校验后自动创建新索引
- 定期调度运行以持续跟踪工作负载变化

## 场景标签

 · 领域:数据库性能调优

## 证据(README 行号)

> L3: AI-assisted index tuning that runs entirely inside SQL Server. One stored procedure collects the
> L77: - An Azure OpenAI (or Microsoft Foundry) resource with a deployed OpenAI model, and its API key or

## 星数曲线

```mermaid
xychart-beta
    title "AI-SQL-Tuner/aisqltuner-index-tuner 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-28", "2026-12-29"]
    y-axis "stars" 9 --> 14
    line [10, 12, 13, 13]
```

2026-11-30 10 → 2026-12-29 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6786fdc3360c` · [字段定义](../../DATASET.md)*
