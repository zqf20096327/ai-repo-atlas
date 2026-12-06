# CloudOpsBench/CloudOpsBench

⭐ 92 · Shell · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/CloudOpsBench/CloudOpsBench) · [官网](https://cloudopsbench.ai) · 组织维护

**面向 AI agent 的云端运维任务基准：45 个 AWS 任务评测**

包含 45 个真实云运维任务的评测套件，覆盖资源下线、迁移、配置变更与故障修复；每个任务附 setup 脚本、agent 指令、自动化检查（grader）与参考解法。任务可在 AWS 模拟器（如 Vera）或真实 AWS 账户上运行，任务逻辑与检查在两种环境下保持一致。仓库提供任务与校验脚本，执行 harness（运行 setup、agent 与评分）由使用者自备；奖励输出为 grader 通过=1、失败=0。部分任务依赖 Terraform，42 个新增任务尚未完成端到端验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 45 个 AWS 运维任务，各带 setup 脚本、grader 与参考解法
- 同一套任务与检查可在模拟器或真实 AWS 上运行
- 提供任务结构校验脚本（validate.py）
- 二值奖励输出：grader 通过=1、失败=0

## 适用场景

- 评测 AI agent 完成云资源下线与清理任务的能力
- 检验 agent 在不破坏其他工作负载的前提下修复故障服务
- 在隔离测试账户中评估 agent 的配置与权限变更操作

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: CloudOpsBench tests whether AI agents can handle cloud operations: fix broken services,
> L31: using the same setup scripts and checks. This repository provides the tasks; you supply

## 星数曲线

```mermaid
xychart-beta
    title "CloudOpsBench/CloudOpsBench 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-21", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 13 --> 99
    line [20, 34, 82, 83, 85, 86, 90, 91, 92, 92]
```

2026-11-01 20 → 2026-12-06 92（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `7080664519c4` · [字段定义](../../DATASET.md)*
