# microsoft/waza

⭐ 1,567 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**评测 AI agent 工作流与技能的 CLI，输出评分证据并接入 CI**

微软出品的 Go CLI：为 skills、prompts、agent 工作流和自定义 agent 编写可复现场景，运行带评分器的试验并留存证据，可生成 CI 回归门禁。支持 MCP 场景、runner 的 checkpoint/lineage 持久执行、OpenTelemetry 遥测导出，以及 azd 扩展形态。安装以预构建二进制脚本为主，源码构建需 Go 1.27.4+、Git LFS、Make、Node.js 与 npm，且不能用 go install。自动检查并提示新版本。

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

- 为 skills/prompts/agent 工作流/MCP 场景运行评分试验并留存证据
- durable execution：checkpoint 创建/恢复与执行 lineage 记录
- 生成 OpenTelemetry 遥测并导出为 OTLP/JSON 或发送到收集器
- 提供预构建二进制、源码构建与 azd 扩展三种安装形态

## 适用场景

- 为 agent 工作流建立可复现的回归评测并接入 CI 门禁
- 对自定义 agent 与 MCP 场景运行带评分器的试验
- 查看每次运行的证据、checkpoint 与执行 lineage

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A Go CLI for evaluating skills, prompts, agent workflows, and custom agents — author repository, CLI, and MCP scenar
> L16: → CI regression gates.
> L24: Install the published binary or run `waza update`; a source build is optional.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/waza 星数(近 23 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1518 --> 1571
    line [1522, 1525, 1529, 1530, 1531, 1534, 1533, 1534, 1536, 1537, 1540, 1542, 1546, 1554, 1555, 1556, 1557, 1558, 1562, 1564, 1566, 1567, 1567]
```

2026-11-30 1,522 → 2026-12-29 1,567（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `66d2059ed137` · [字段定义](../../DATASET.md)*
