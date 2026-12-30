# huggingface/Repo2RLEnv

⭐ 918 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/huggingface/Repo2RLEnv) · [官网](https://huggingface.github.io/Repo2RLEnv/) · 组织维护

**为 coding agent 把代码仓库转成可验证的 RL 环境任务**

将仓库、Pull Request、agent 轨迹与任务种子转换为 Harbor 格式任务，每个任务包含指令、起始环境、验证器与参考解；本工具负责生成与审查任务，Harbor 负责在其上运行 agent。提供 pr_diff、pr_runtime、Tasksmith 及多项研究配方等流水线，任务质量通过统一标签（unverified/verified/needs_repair/blocked）标注，可发布到 Hugging Face Hub 的数据集集合。使用需 Python 3.12+ 与 GitHub CLI；执行任务需 Docker，PR-diff 评分需要模型裁判（API key）。默认开启使用量上报，可用环境变量关闭。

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

- 多种输入源（仓库/PR/轨迹/种子）转 Harbor 任务，含指令、环境、验证器与参考解
- 内置 SWE-smith、R2E-Gym、Tasksmith 等多项流水线配方，实现均在本仓库内
- 任务带 unverified/verified/needs_repair/blocked 统一质量标签
- 支持 Hugging Face Jobs 远程构建与任务发布到 Hub

## 适用场景

- 把 merged PR 转成可训练/评测的 coding agent 任务
- 基于录制的 agent 会话构建轨迹来源的环境任务
- 发布私有 RL 环境数据集到 Hugging Face Hub
- 用 Tasksmith 批量生成并审查任务环境

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L21: Repo2RLEnv turns repositories, pull requests, agent trajectories and task seeds into
> L24: Repo2RLEnv generates and reviews the tasks; Harbor runs agents against them.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/Repo2RLEnv 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 804 --> 928
    line [814, 815, 819, 822, 825, 826, 830, 831, 852, 867, 870, 871, 875, 876, 878, 880, 881, 883, 896, 903, 907, 909, 911, 913, 915, 918]
```

2026-12-01 814 → 2026-12-30 918（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `9694c15c949f` · [字段定义](../../DATASET.md)*
