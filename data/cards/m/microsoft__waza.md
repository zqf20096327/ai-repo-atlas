# microsoft/waza

⭐ 1,562 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**评测 AI agent 工作流与技能的可复现 CLI，含 CI 集成**

Go 编写的命令行工具，用于对技能、提示词、agent 工作流与自定义 agent 做评测：编写仓库、CLI 与 MCP 场景，运行带评分器的分级试验并检查证据，支持 CI 回归门禁。提供二进制安装脚本（macOS/Linux/Windows）与源码构建（需 Go、Git LFS、Make、Node.js），也可作为 Azure Developer CLI 扩展安装。含 durable execution、checkpoint、OpenTelemetry 遥测导出等机制；v0.39.0 起的多数新特性依赖特定版本，平台、付费调用等存在限制。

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

- 场景化的分级试验与证据检查，支持 CI 回归门禁
- 支持 MCP 场景与 AgentV 断言转换
- durable execution：logical attempts、lineage 与 checkpoint 恢复
- 生成 OTLP/JSON 遥测并导出到任意 OTLP/HTTP 收集器

## 适用场景

- 为 agent 工作流建立可复现的评测与回归门禁
- 在 CI 中拦截 agent 行为退化
- 对自定义 agent 与技能运行带评分器的批量试验
- 导出评测执行的追踪与指标供监控使用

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `433cfab58bb1` · [字段定义](../../DATASET.md)*
