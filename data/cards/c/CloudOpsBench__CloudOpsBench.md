# CloudOpsBench/CloudOpsBench

⭐ 101 · Shell · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/CloudOpsBench/CloudOpsBench) · [官网](https://cloudopsbench.ai) · 组织维护

**评测 AI agent 云运维能力的 45 个 AWS 任务基准**

面向云运维场景的 AI agent 评测基准，收录 45 个 AWS 任务，覆盖下线退役、迁移整合、配置变更与故障修复四类操作。每个任务附带 setup 脚本、agent 指令、自动评分器与参考解法；任务可在 AWS 模拟器（如 Vera）或真实 AWS 账户上运行，逻辑与检查保持一致。仓库仅提供任务本体，执行 harness 由使用者自备。README 声明 42 个新任务尚未通过 oracle 与负控验证，Docker/Harbor 生命周期执行仍属发布门控。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 45 个真实云运维任务，含 setup 脚本、评分器与参考解法
- 同一套任务可在模拟器或真实 AWS 上运行
- 奖励定义：评分器通过为 1，显式失败为 0
- 提供任务结构校验脚本与生命周期契约

## 适用场景

- 评测 agent 处理 AWS 资源下线与清理任务的能力
- 在隔离测试账户中检验 agent 的故障修复与配置变更水平
- 作为云运维 agent 研究的对比基准

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: CloudOpsBench tests whether AI agents can handle cloud operations: fix broken services,
> L10: The suite includes 45 AWS tasks. Each comes with a setup script, instructions for the

## 星数曲线

```mermaid
xychart-beta
    title "CloudOpsBench/CloudOpsBench 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 90 --> 102
    line [91, 92, 93, 97, 98, 99, 100, 101, 101]
```

2026-12-03 91 → 2027-01-01 101（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `82530158e0cb` · [字段定义](../../DATASET.md)*
