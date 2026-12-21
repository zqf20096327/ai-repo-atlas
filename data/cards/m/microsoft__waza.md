# microsoft/waza

⭐ 1,556 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**微软的 AI agent 工作流评测 CLI：可重复场景、评分与证据**

Go 编写的 CLI 工具，用于对 skills、prompts、agent 工作流与自定义 agents 进行评测：编写 author/CLI/MCP 场景，运行带评分的试验，检查证据，并通过 CI 回归门禁集成到持续集成流程。支持 grader、证据记录、OpenTelemetry 遥测导出、checkpoint 与断点续跑等机制。安装方式包括安装脚本二进制、PowerShell、源码构建（需 Go、Git LFS、Make、Node.js、npm）以及 azd 扩展。生成 llms.txt/llms-full.txt 供 AI 工具直接读取文档。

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

- 可重复场景的分级试验（graded trials）与证据检查
- CI 回归门禁与生成的 CI 集成
- 持久执行：逻辑尝试、lineage、checkpoint 创建与恢复
- 生成 llms.txt 索引供 AI coding 工具直接消费文档

## 适用场景

- 在 CI 中为 agent 工作流设置回归门禁
- 为自定义 agent 与 skills 编写可重复评测场景
- 导出执行遥测到 OTLP 收集器做运行监控

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A Go CLI for evaluating skills, prompts, agent workflows, and custom agents — author repository, CLI, and MCP scenar
> L16: → CI regression gates.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/waza 星数(近 21 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1514 --> 1559
    line [1517, 1518, 1520, 1521, 1522, 1525, 1529, 1530, 1531, 1534, 1533, 1534, 1536, 1537, 1540, 1542, 1546, 1554, 1555, 1556, 1556]
```

2026-11-22 1,517 → 2026-12-21 1,556（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e7fb57bf60ee` · [字段定义](../../DATASET.md)*
