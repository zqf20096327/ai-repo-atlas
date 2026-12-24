# microsoft/waza

⭐ 1,564 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**给开发者评测 AI agent 工作流与技能的分级试验 CLI**

Go 编写的命令行工具，用于对技能、提示词、agent 工作流和自定义 agent 做可复现评测：编写仓库/CLI/MCP 场景，运行带评分器的分级试验，检视证据，并接入 CI 回归门禁。支持 mock 模式验证 harness 本身、 authenticated 工作流评测、checkpoint 恢复与 OpenTelemetry 遥测导出。提供预编译二进制安装、源码构建和 azd 扩展三种分发形态；mock 检查不反映 agent 真实质量，原生 sandbox provider 未包含在当前版本。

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

- 带评分器与证据的分级试验，可作 CI 回归门禁
- durable execution：checkpoint 创建/恢复与执行 lineage 记录
- 导出 OTLP/JSON 或推送 OTLP/HTTP 收集器的执行遥测
- 生成 llms.txt/llms-full.txt 供 AI agent 直接消费文档

## 适用场景

- 为 agent 工作流建立可复现的评测场景与证据留档
- 在 CI 中做评测回归门禁防止能力退化
- 用 mock 场景验证 harness 与流程配置是否正确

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7fd1b9c9ff1d` · [字段定义](../../DATASET.md)*
