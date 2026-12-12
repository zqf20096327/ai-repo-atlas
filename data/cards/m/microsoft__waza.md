# microsoft/waza

⭐ 1,536 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**给 AI agent 开发者用的 CLI，评估 agent 工作流与技能**

Go 编写的命令行工具，用于评估 skills、prompts、agent 工作流与自定义 agent：编写仓库、CLI 与 MCP 场景，运行带评分的试验并检查证据。支持 CI 回归门禁、durable execution（checkpoint/lineage）、OpenTelemetry 遥测导出、Harbor 互操作与 azd 扩展形态；提供生成的 llms.txt 供 agent 直接消费文档。使用遥测默认开启（CI 中不采集），可用参数关闭。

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

- 可重复场景评分试验：graders、证据记录与 CI 回归门禁
- durable execution：checkpoint 创建/恢复与执行 lineage 记录
- 支持 Harbor 导入导出与 --engine harbor 互操作
- 生成 llms.txt/llms-full.txt 供 AI agent 直接读取文档

## 适用场景

- 为 agent 工作流建立可重复的评估场景与评分
- 在 CI 中做回归门禁防止 agent 行为退化
- 导出执行遥测到 OTLP 收集器做运行观测

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A Go CLI for evaluating skills, prompts, agent workflows, and custom agents — author repository, CLI, and MCP scenar
> L17: Mock success checks the harness, not agent quality or live service safety.
> L96: **v0.40.0 added** bounded

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/waza 星数(近 18 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1507 --> 1538
    line [1509, 1511, 1513, 1515, 1516, 1517, 1518, 1520, 1521, 1522, 1525, 1529, 1530, 1531, 1534, 1533, 1534, 1536]
```

2026-11-13 1,509 → 2026-12-12 1,536（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7dcd7b83135e` · [字段定义](../../DATASET.md)*
