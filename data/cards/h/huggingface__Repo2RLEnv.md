# huggingface/Repo2RLEnv

⭐ 903 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/huggingface/Repo2RLEnv) · [官网](https://huggingface.github.io/Repo2RLEnv/) · 组织维护

**把代码仓库转成可训练评测的 RL 环境任务**

Repo2RLEnv 将仓库、PR、agent 轨迹和任务种子转换为 Harbor 格式任务，每个任务含指令、起始环境、验证器与参考解；生成后经检查与审查流程，任务带 unverified/verified/needs_repair/blocked 标签。提供 pr_diff、pr_runtime、Tasksmith 及多项研究配方等 pipeline，可发布数据集到 Hugging Face Hub。需 Python 3.12+ 与 GitHub CLI；执行任务需 Docker 与模型裁判 API key，PR-diff 评分依赖模型裁判，缺席则判为未评分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多类 pipeline：pr_diff/pr_runtime/code_instruct/trajectory_to_env 等
- Tasksmith 用 agent 自动调研 PR 并构建任务与验证器
- 任务统一标签体系（unverified/verified/needs_repair/blocked）
- 内置 SWE-smith、R2E-Gym 等多项研究配方的实现

## 适用场景

- 为编码 agent 构建可验证的强化学习训练任务
- 把已合并的 PR 或 agent 轨迹转换成评测环境
- 在 Hugging Face Hub 上发布和分享任务数据集

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L21: Repo2RLEnv turns repositories, pull requests, agent trajectories and task seeds into
> L24: Repo2RLEnv generates and reviews the tasks; Harbor runs agents against them.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/Repo2RLEnv 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 797 --> 912
    line [806, 808, 812, 813, 814, 815, 819, 822, 825, 826, 830, 831, 852, 867, 870, 871, 875, 876, 878, 880, 881, 883, 896, 903]
```

2026-11-24 806 → 2026-12-23 903（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `4cca81380b96` · [字段定义](../../DATASET.md)*
