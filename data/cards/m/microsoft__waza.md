# microsoft/waza

⭐ 1,533 · Go · MIT · 推送 2026-12-08 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**评估 AI agent 工作流与技能的 CLI 测试工具**

Go 编写的命令行工具，用于评估 skills、prompts、agent 工作流与自定义 agents：编写场景（repository、CLI、MCP）、运行带评分的试验（graders）、检查证据（evidence），并支持 CI 回归门禁。支持持久执行、checkpoint 创建/恢复、执行溯源与 OpenTelemetry 遥测导出。提供安装脚本、源码构建与 azd 扩展三种分发方式；产品遥测默认开启，可用环境变量或配置关闭。Mock 结果只验证 harness 本身，不代表 agent 质量或线上服务安全性。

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

- 可重复场景 + graders + 证据检查的 agent 评估 CLI
- checkpoint 创建/恢复与执行 attempt lineage
- runner telemetry 导出 OTLP/JSON 或发送到 OTLP/HTTP collector
- 提供 azd 扩展与生成式 CI 回归门禁

## 适用场景

- 在 CI 中为 agent 工作流建立回归门禁
- 对自定义 agent 与 skills 运行带评分的试验
- 导出评估运行的 OpenTelemetry 遥测做分析

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A Go CLI for evaluating skills, prompts, agent workflows, and custom agents — author repository, CLI, and MCP scenar
> L17: → CI regression gates.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/waza 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1417 --> 1544
    line [1427, 1506, 1508, 1509, 1511, 1513, 1515, 1516, 1517, 1518, 1520, 1521, 1522, 1525, 1529, 1530, 1531, 1534, 1533, 1533]
```

2026-11-07 1,427 → 2026-12-08 1,533（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6d1d7829f0e4` · [字段定义](../../DATASET.md)*
