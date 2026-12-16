# DeepGym/deepgym

⭐ 82 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/DeepGym/deepgym) · [官网](https://deepgym.io) · 组织维护

**给 RL 训练团队与研究者的可验证奖励环境库**

DeepGym 是一个 Python 库，用于构建带可验证奖励的 RL 环境并记录 agent 轨迹：内置 QA 门用捷径答案（空答案、作弊答案）攻击环境，验证器与答案分进程隔离运行（无网络、只回传纯数据），基础设施故障时返回无裁决而非 0 分，避免污染训练基线。提供 38 个内置环境、基准导入（SWE-bench Pro、BigCodeBench 等）、轨迹导出（JSONL/Parquet/ATIF）、本地 Web UI 与 REST API，并与 TRL、verl、OpenRLHF、Axolotl 等训练框架集成。训练者与研究 RL 环境构建者是目标用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- QA 门：用空答案/作弊答案攻击环境，任何环境作弊得奖励即判失败
- 答案与验证器分进程隔离运行，基础设施故障返回无裁决而非 0 分
- 轨迹逐步记录含出处、token 用量与成本，支持 JSONL/Parquet/ATIF 导出
- 38 个内置环境，兼容 verl/TRL/OpenRLHF/Axolotl 训练框架

## 适用场景

- 为 GRPO 等强化学习训练构建防奖励作弊的环境
- 记录并导出 agent 轨迹作为训练数据集
- 对比 base 模型与 checkpoint 在同一任务上的 pass@k 表现
- 组织专家盲评队列并校准 LLM judge

## 场景标签

`强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: DeepGym is a Python library for teams that build gyms and trace datasets, and for
> L67: |Traces|Agent episodes are recorded step by step with their provenance, token usage and cost, and exported as JSONL
> L216: |Training and eval|[verl][verl] (reward function and agent loops), [TRL][trl], [OpenRLHF][openrlhf], [Axolotl][axo

## 星数曲线

```mermaid
xychart-beta
    title "DeepGym/deepgym 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-20", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-16"]
    y-axis "stars" 16 --> 89
    line [25, 22, 76, 82, 83, 82, 82]
```

2026-11-17 25 → 2026-12-16 82（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c13cf8eb4acb` · [字段定义](../../DATASET.md)*
