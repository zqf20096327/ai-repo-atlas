# microsoft/waza

⭐ 1,555 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**微软的 AI agent 工作流评测 CLI：可重复场景、评分与证据**

Go 编写的命令行工具，用于对 skills、prompts、agent 工作流与自定义 agent 做评测：编写仓库、CLI 与 MCP 场景，运行带评分器的试验，检查证据，并可集成 CI 作为回归门槛。支持持久化执行（checkpoint/lineage）、OpenTelemetry 遥测导出、Harbor 互操作，内置 copilot-sdk 执行器。可安装预编译二进制、从源码构建或作为 azd 扩展使用；源码构建需 Go、Git LFS、Make、Node.js 与 npm。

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

- 编写场景并运行带评分器的试验，输出证据供检查
- 持久化执行：checkpoint 创建/恢复与执行 lineage 记录
- runner telemetry 导出 OTLP/JSON 或推送 OTLP/HTTP collector
- Harbor 导出/导入与 --engine harbor 互操作，提供 azd 扩展形态

## 适用场景

- 为 agent 工作流建立可重复的评测场景与回归门槛
- 在 CI 中通过评分结果拦截质量回退
- 记录并审查每次评测运行的证据与执行血缘

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A Go CLI for evaluating skills, prompts, agent workflows, and custom agents — author repository, CLI, and MCP scenar
> L126: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/waza 星数(近 21 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1511 --> 1559
    line [1515, 1516, 1517, 1518, 1520, 1521, 1522, 1525, 1529, 1530, 1531, 1534, 1533, 1534, 1536, 1537, 1540, 1542, 1546, 1554, 1555]
```

2026-11-20 1,515 → 2026-12-19 1,555（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d3a9aa1031ad` · [字段定义](../../DATASET.md)*
