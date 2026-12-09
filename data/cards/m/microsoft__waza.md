# microsoft/waza

⭐ 1,533 · Go · MIT · 推送 2026-12-08 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**微软的 agent 工作流评测 CLI：可重复场景、评分与 CI 集成**

Go 编写的命令行工具，用于评测技能、提示词、agent 工作流与自定义 agent：编写仓库、CLI 与 MCP 场景，运行带评分的试验并检查证据。提供离线 harness、带认证的工作流评测与 CI 回归门禁路径；支持 Harbor 导入导出、持久执行与检查点恢复、OpenTelemetry 遥测导出，以及 GitHub Copilot CLI 作为 copilot-sdk 执行器。发布版默认启用产品使用遥测（CI 中不采集）。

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

- 场景编写、评分试验与证据检查的评测流程
- 持久执行：逻辑尝试、血缘记录与检查点创建/恢复
- runner telemetry 导出 OTLP/JSON 或推送 OTLP/HTTP 收集器
- 提供独立二进制、源码构建与 azd 扩展三种安装途径

## 适用场景

- 为 agent 工作流建立可重复的回归评测并在 CI 中做质量门禁
- 对 agent 运行产生的证据与遥测做检查与导出
- 以 Mock 成功路径验证 harness 本身的正确性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A Go CLI for evaluating skills, prompts, agent workflows, and custom agents — author repository, CLI, and MCP scenar
> L17: → CI regression gates.
> L116: Download and install the latest pre-built binary with the Bash install script on macOS, Linux, or Windows Bash env

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/waza 星数(近 19 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 1504 --> 1536
    line [1506, 1508, 1509, 1511, 1513, 1515, 1516, 1517, 1518, 1520, 1521, 1522, 1525, 1529, 1530, 1531, 1534, 1533, 1533]
```

2026-11-08 1,506 → 2026-12-09 1,533（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `40c7d3beee77` · [字段定义](../../DATASET.md)*
