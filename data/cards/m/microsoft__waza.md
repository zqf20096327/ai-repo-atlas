# microsoft/waza

⭐ 1,531 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**微软出品的 CLI：以可复现场景评测 AI agent 工作流与技能**

Go 编写的命令行工具，用于对技能、提示词、agent 工作流和自定义 agent 做评测：编写仓库/CLI/MCP 场景，运行带评分（grader）与证据记录的试验，并接入 CI 做回归门禁。支持 MCP mock、AgentV 断言转换、OpenTelemetry 遥测导出、检查点与恢复等机制。提供 macOS/Linux/Windows 安装脚本与源码构建，另有 azd 扩展分发形态；发布版默认开启可关闭的产品使用遥测。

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

- 可复现场景 + grader + 证据链的 agent 评测框架
- CI 集成与生成的回归门禁
- 任务级 MCP mock 与执行溯源（execution provenance）
- 检查点创建/恢复、血统记录与 OTLP 遥测导出

## 适用场景

- 在 CI 中对 agent 工作流做回归测试门禁
- 以带评分的重复试验对比不同 prompt 或技能版本
- 为 agent 运行收集证据与 OpenTelemetry 追踪数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A Go CLI for evaluating skills, prompts, agent workflows, and custom agents — author repository, CLI, and MCP scenar
> L17: → CI regression gates.
> L146: Waza bundles the GitHub Copilot CLI used by the `copilot-sdk` executor and extracts it and its runtime assets to a

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/waza 星数(近 18 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1417 --> 1541
    line [1496, 1427, 1506, 1508, 1509, 1511, 1513, 1515, 1516, 1517, 1518, 1520, 1521, 1522, 1525, 1529, 1530, 1531]
```

2026-11-01 1,496 → 2026-12-05 1,531（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `638c8e263e4b` · [字段定义](../../DATASET.md)*
