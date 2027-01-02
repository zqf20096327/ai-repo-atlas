# microsoft/waza

⭐ 1,576 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**评测 AI agent 工作流与技能的 Go 命令行测试工具**

微软出品的 Go CLI，用于对技能、提示、agent 工作流和自定义 agent 编写可复现场景并运行打分试验，检查证据并接入 CI 回归门禁。支持离线 harness 快速上手与带认证的工作流评测，内置 grader、MCP 场景、checkpoint 与 runner 遥测（OpenTelemetry 导出），可生成本地 Lab 面板。分发方式包括预编译二进制安装脚本、源码构建（需 Go/Node/Git LFS）以及 azd 扩展形式，独立版本线。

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

- 可复现场景 + grader + 证据检查的 agent 评测 CLI
- 支持 durable execution：checkpoint 创建/恢复与执行 lineage 记录
- runner telemetry 导出 OTLP/JSON 或推送 OTLP/HTTP collector
- 以独立 CLI、azd 扩展双形式发布，支持后台自动更新通知

## 适用场景

- 在 CI 中对 agent 工作流做回归测试门禁
- 为自定义 agent 和技能编写可重复的评测场景
- 采集与导出 agent 执行的遥测与证据链

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A Go CLI for evaluating skills, prompts, agent workflows, and custom agents — author repository, CLI, and MCP scenar
> L16: → CI regression gates.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/waza 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1525 --> 1578
    line [1529, 1530, 1531, 1534, 1533, 1534, 1536, 1537, 1540, 1542, 1546, 1554, 1555, 1556, 1557, 1558, 1562, 1564, 1566, 1567, 1572, 1574, 1574]
```

2026-12-03 1,529 → 2027-01-02 1,574（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4a2b85244283` · [字段定义](../../DATASET.md)*
