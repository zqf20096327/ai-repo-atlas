# microsoft/waza

⭐ 1,572 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**微软出品的 Agent 工作流评测 CLI：可重复场景+评分+证据**

一个用 Go 编写的 CLI 工具，用于对技能、提示词、Agent 工作流与自定义 agent 进行评测：编写仓库、CLI 与 MCP 场景，运行带评分的试验并检查证据记录。支持 CI 回归门禁、OpenTelemetry 证据追踪、检查点与持久执行恢复，可导出 Harbor 互通格式。安装方式包括预构建二进制脚本、源码构建与 azd 扩展。注意：使用 LFS 产物，无法通过 go install 安装；原生沙箱 provider 未包含。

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

- 带评分的试验执行与证据记录，支持 CI 回归门禁
- v0.41.0 起支持持久执行：逻辑尝试、检查点、恢复与血缘记录
- runner telemetry 导出 OTLP/JSON 或发送至 OTLP/HTTP 收集器
- 提供 azd 扩展发行渠道与后台自动更新提示

## 适用场景

- 为 agent 技能与工作流编写可重复的评测场景
- 在 CI 中设置回归门禁防止 agent 行为退化
- 对评测运行做证据审计与 OpenTelemetry 追踪

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A Go CLI for evaluating skills, prompts, agent workflows, and custom agents — author repository, CLI, and MCP scenar
> L16: → CI regression gates.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/waza 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 1517 --> 1577
    line [1522, 1525, 1529, 1530, 1531, 1534, 1533, 1534, 1536, 1537, 1540, 1542, 1546, 1554, 1555, 1556, 1557, 1558, 1562, 1564, 1566, 1567, 1572]
```

2026-12-01 1,522 → 2026-12-31 1,572（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5123371beddc` · [字段定义](../../DATASET.md)*
