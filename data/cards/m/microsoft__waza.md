# microsoft/waza

⭐ 1,562 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**给开发者提供 AI agent 工作流评测的 Go CLI 工具**

微软发布的 Go 命令行工具，用于对技能、提示词、agent 工作流与自定义 agent 进行可复现场景评测：编写仓库/CLI/MCP 场景、运行打分试验、检查证据，并接入 CI 回归门禁。提供二进制安装脚本（macOS/Linux/Windows PowerShell）、源码构建与 azd 扩展三种获取途径；内置 runner 执行记录、checkpoint 恢复、OpenTelemetry 遥测导出、Harbor 互操作等机制；后台自动检查版本更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可复现场景评测：graders、evidence 与 CI 回归门禁
- durable execution：逻辑尝试、lineage、checkpoint 创建与恢复
- OpenTelemetry 遥测导出（OTLP/JSON 或 OTLP/HTTP collector）
- 支持二进制安装、源码构建与 azd 扩展三种途径

## 适用场景

- 为 agent 工作流建立可重复的评测流程
- 在 CI 中设置 agent 回归门禁
- 检视评测运行的证据与遥测数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A Go CLI for evaluating skills, prompts, agent workflows, and custom agents — author repository, CLI, and MCP scenar
> L16: → CI regression gates.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/waza 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1516 --> 1566
    line [1520, 1521, 1522, 1525, 1529, 1530, 1531, 1534, 1533, 1534, 1536, 1537, 1540, 1542, 1546, 1554, 1555, 1556, 1557, 1558, 1562]
```

2026-11-25 1,520 → 2026-12-24 1,562（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f45b06d1a4b5` · [字段定义](../../DATASET.md)*
