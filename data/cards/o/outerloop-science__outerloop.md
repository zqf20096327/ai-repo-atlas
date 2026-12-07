# outerloop-science/outerloop

⭐ 48 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/outerloop-science/outerloop) · [官网](https://outerloop.science) · 组织维护

**在自有代码库上运行自动科研 agent，以 PR 形式交付基准改进**

Outerloop 在用户自己的研究代码上运行 AI agent：agent 提出假设并写代码改动，在用户的集群/GPU 上跑实验，内核按同 seed 对基准重测，judge 审核通过后以 pull request 交付并附书面报告（失败尝试也记录）。支持 Slurm 或单机 GPU，预算（GPU 时/次数）由内核强制执行，默认 PR 需人工确认合并。需 Python 3.12+、uv、Git 与 API key；另含独立的 PR 评审模式。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整循环：提出→实验→重测→审核→PR，含失败尝试报告
- 内核强制预算（GPU-hours、每周次数），噪声不计为改进
- 支持 Slurm 集群或单机 GPU，PR 默认等待人工审核
- 可接入 Claude Code、Codex、hermes-agent 及自托管端点

## 适用场景

- 让 agent 在自己的研究代码库上迭代优化基准指标
- 在 Slurm 集群上以受控预算自动跑实验并产出 PR
- 对已有 PR 获得独立的 agent 评审意见

## 场景标签

`编码 Agent` `多智能体` `科研工具` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Autoresearch agents that improve your benchmark.**
> L12: Outerloop runs AI agents on your own research code. An agent proposes a
> L13: change, runs the experiment on your cluster, and opens a pull request only

## 星数曲线

```mermaid
xychart-beta
    title "outerloop-science/outerloop 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-22", "2026-11-23", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 36 --> 49
    line [37, 41, 42, 43, 44, 45, 46, 47, 48, 48]
```

2026-11-07 37 → 2026-12-07 48（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `10beb36c1452` · [字段定义](../../DATASET.md)*
