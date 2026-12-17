# microsoft/waza

⭐ 1,546 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**微软的 AI agent 工作流与技能评测 CLI**

Go 编写的命令行工具，用于评测技能、提示词、agent 工作流与自定义 agent：编写仓库、CLI 与 MCP 场景，运行带评分的试验并检查证据。机制包括可复现场景、grader 评分器、证据留存、durable 执行（attempt/lineage/checkpoint）、OpenTelemetry 遥测导出与 CI 回归门禁。提供独立二进制、源码构建与 azd 扩展三种获取方式；场景编写、assurance profile、可选 dashboard Lab 等自 v0.39.0 起包含。Mock success 仅检查 harness 本身，不检验 agent 质量或线上服务安全。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 场景化评测：场景编写、预检、评分试验与证据检查
- durable 执行：attempt/lineage 记录、checkpoint 创建与恢复、独立聚合
- runner telemetry 从执行文档导出 OTLP/JSON 或推送 OTLP/HTTP collector
- 提供独立 CLI、源码构建与 azd 扩展，含自动更新通知

## 适用场景

- 为 agent 工作流建立可复现的评测场景与评分标准
- 在 CI 中设置回归门禁拦截性能退化
- 通过 runner telemetry 导出执行追踪与指标做运行分析

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A Go CLI for evaluating skills, prompts, agent workflows, and custom agents — author repository, CLI, and MCP scenar
> L16: → CI regression gates.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/waza 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1510 --> 1549
    line [1513, 1515, 1516, 1517, 1518, 1520, 1521, 1522, 1525, 1529, 1530, 1531, 1534, 1533, 1534, 1536, 1537, 1540, 1542, 1546]
```

2026-11-18 1,513 → 2026-12-17 1,546（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `7d1223f3cd60` · [字段定义](../../DATASET.md)*
