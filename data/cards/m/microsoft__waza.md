# microsoft/waza

⭐ 1,557 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**评测 AI agent 工作流与技能的 Go CLI 工具**

微软开源的 Go 语言 CLI，用于对 skills、prompts、agent 工作流和自定义 agent 进行评测：编写仓库/CLI/MCP 场景，运行带评分（graders）的试验并查看证据，支持 CI 回归门禁与离线 harness。安装方式包括预构建二进制脚本、源码构建（需 Go、Git LFS、Make、Node.js、npm）以及 azd 扩展形式，独立 CLI 与 azd 扩展各自独立版本化发布。文档可经 llms.txt 索引供 AI 工具直接消费。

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

- 编写场景、运行评分试验并检查证据的 CLI
- CI 集成支持回归门禁
- 提供二进制、源码构建与 azd 扩展三种安装途径
- 生成 llms.txt/llms-full.txt 供 AI agent 消费文档

## 适用场景

- 为 agent 工作流建立可复现的评测场景
- 在 CI 中对 agent 行为做回归门禁
- 审查评测运行的证据与日志

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A Go CLI for evaluating skills, prompts, agent workflows, and custom agents — author repository, CLI, and MCP scenar
> L16: → CI regression gates.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/waza 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 1515 --> 1560
    line [1518, 1520, 1521, 1522, 1525, 1529, 1530, 1531, 1534, 1533, 1534, 1536, 1537, 1540, 1542, 1546, 1554, 1555, 1556, 1557]
```

2026-11-23 1,518 → 2026-12-22 1,557（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `86aadccfaf78` · [字段定义](../../DATASET.md)*
