# DeepGym/deepgym

⭐ 83 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/DeepGym/deepgym) · [官网](https://deepgym.io) · 组织维护

**构建可验证奖励的 RL 环境库并记录 agent 轨迹**

Python 库，面向构建 gym 与轨迹数据集的团队和在其上训练模型的研究者。核心机制：QA 门在训练前用空答案、桩答案、奖励劫持答案攻击环境；验证器与答案进程隔离、无网络；基础设施故障不给判定而非计 0 分。内置 38 个环境与基准导入（SWE-bench Pro、Terminal-Bench 2.0 等），支持 TRL/verl/OpenRLHF/Axolotl 训练集成，逐步记录 agent 轨迹（token 用量与成本）并导出 JSONL/Parquet/ATIF，附带本地 Web UI 与 HTTP API。许可证为 PolyForm Noncommercial，本地 Linux 运行需 bubblewrap。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- QA 门用奖励劫持答案攻击环境，未通过即判失败
- 答案与验证器进程隔离运行，基础设施故障返回无判定
- 轨迹逐步记录出处、token 用量与成本，导出 JSONL/Parquet/ATIF
- 38 个内置环境、5 个 computer-use 桌面与多基准导入

## 适用场景

- 为 RLHF/GRPO 训练构建带可信奖励的代码与 agent 环境
- 记录并导出 agent 轨迹作为训练数据集
- 对比两个模型或 agent 在同一任务集上的通过率与显著性
- 组织专家盲评队列并校准 LLM 判分

## 场景标签

`强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: DeepGym is a Python library for teams that build gyms and trace datasets, and for
> L65: |A QA gate|Before you train, `deepgym qa` attacks each environment with answers that should earn nothing: empty, st
> L216: |Training and eval|[verl][verl] (reward function and agent loops), [TRL][trl], [OpenRLHF][openrlhf], [Axolotl][axo

## 星数曲线

```mermaid
xychart-beta
    title "DeepGym/deepgym 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-20", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 16 --> 89
    line [38, 26, 25, 22, 76, 82, 83, 83]
```

2026-11-07 38 → 2026-12-07 83（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a27ed773971d` · [字段定义](../../DATASET.md)*
