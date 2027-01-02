# microsoft/waza

⭐ 1,574 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**给开发者的 AI agent 工作流评测 CLI：可重复场景+评分+CI 集成**

Go 编写的命令行工具，用于对 skills、prompts、agent 工作流与自定义 agent 做测试与评估：作者可编写场景（CLI/MCP/仓库），运行带评分器（graders）与证据记录的试验，并接入 CI 作为回归门禁。支持 mock 成功检查（只验证 harness 本身）、Harbor 互操作导入导出、持久执行（checkpoint/lineage/恢复）、OpenTelemetry 遥测导出，以及 azd 扩展分发形式。v0.43.0 为最新独立 CLI 版本，后续开发将并入其他形态。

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

- 场景化评测：编写 CLI/agent/MCP 场景，运行带 graders 与证据的分级试验
- CI 回归门禁与 Harbor 引擎互操作（--engine harbor、导入导出）
- 持久执行：checkpoint 创建/恢复、尝试 lineage 与聚合
- 三渠道安装：Bash/PowerShell 二进制脚本、GitHub Releases、源码构建

## 适用场景

- 把 agent 工作流的评估纳入 CI，作为每次提交的回归门禁
- 为自定义 agent 与 skills 编写可重复的评测场景并留存证据
- 用 mock 模式验证评测 harness 配置本身是否正确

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7f965e494883` · [字段定义](../../DATASET.md)*
