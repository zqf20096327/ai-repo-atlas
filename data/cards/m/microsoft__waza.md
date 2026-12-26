# microsoft/waza

⭐ 1,564 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**微软出品的 Agent 工作流评测 CLI：可复现场景、评分、证据与 CI 集成**

Go 编写的命令行工具，用于评测 skills、prompts、agent 工作流与自定义 agent：编写仓库/CLI/MCP 场景，运行带评分器的分级试验并检查证据。提供离线 harness、认证工作流评测、CI 回归门禁、durable execution（尝试/lineage/checkpoint）、OpenTelemetry 遥测导出，并可作为 azd 扩展或独立 CLI 安装。需注意版本边界：多个特性按版本逐步引入，且部分修复仅在源码中、未包含在已发布产物中。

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

- 场景化分级试验：graders、证据记录与 CI 回归门禁
- durable execution：逻辑尝试、lineage、checkpoint 创建与恢复
- runner telemetry 可导出 OTLP/JSON 或发送到 OTLP/HTTP collector
- 三种安装途径：预编译二进制脚本、源码构建、azd 扩展

## 适用场景

- 为 agent 工作流建立可复现的评测与回归门禁
- 在 CI 中对 agent/skill 变更做自动化验证
- 审计 agent 运行的证据与遥测数据

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A Go CLI for evaluating skills, prompts, agent workflows, and custom agents — author repository, CLI, and MCP scenar
> L126: ## Installation
> L150: Prerequisites depend on the revision: current source/HEAD requires Go 1.27.5+, while the `v0.42.9` tag checked out

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/waza 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1517 --> 1568
    line [1521, 1522, 1525, 1529, 1530, 1531, 1534, 1533, 1534, 1536, 1537, 1540, 1542, 1546, 1554, 1555, 1556, 1557, 1558, 1562, 1564, 1564]
```

2026-11-27 1,521 → 2026-12-26 1,564（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f3e54e24ad6f` · [字段定义](../../DATASET.md)*
