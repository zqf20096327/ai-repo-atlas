# huggingface/Repo2RLEnv

⭐ 903 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/huggingface/Repo2RLEnv) · [官网](https://huggingface.github.io/Repo2RLEnv/) · 组织维护

**把代码仓库转成可验证 RL 环境的任务生成工具**

将仓库、PR、agent 轨迹和任务种子转换为 Harbor 格式任务，每个任务含指令、起始环境、验证器与参考方案；内置 pr_diff、pr_runtime、Tasksmith 等多条流水线与一批研究配方。生成后可校验任务质量并按 unverified/verified 等标签分级，任务可发布到 Hugging Face Hub 数据集。需 Python 3.12+ 与 GitHub CLI；执行任务需 Docker，PR-diff 评分需模型裁判 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多条任务生成流水线：pr_diff、pr_runtime、cve_patches、trajectory_to_env 等
- Tasksmith 用 LangGraph 驱动 agent 自动设计任务与验证器
- 任务带 unverified/verified/needs_repair/blocked 统一标签与质量审查流程
- 支持通过 HF Jobs 远程构建并发布私有任务数据集

## 适用场景

- 为自己的代码库批量生成可训练/评测的 coding agent 任务
- 复现 SWE-smith、R2E-Gym 等研究配方构建 RL 环境
- 把生成任务发布为 Hub 数据集供他人训练评测

## 场景标签

`强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L21: Repo2RLEnv turns repositories, pull requests, agent trajectories and task seeds into
> L24: Repo2RLEnv generates and reviews the tasks; Harbor runs agents against them.
> L95: Native generation uses local Docker when it executes code. Tasksmith and research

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `cb337cf3cf1c` · [字段定义](../../DATASET.md)*
