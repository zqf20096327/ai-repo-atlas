# huggingface/Repo2RLEnv

⭐ 918 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/huggingface/Repo2RLEnv) · [官网](https://huggingface.github.io/Repo2RLEnv/) · 组织维护

**给开发者把代码仓库转成可训练/评测的编码智能体 RL 环境**

Repo2RLEnv 以 Python 包和 CLI 形式提供，从仓库、agent 轨迹、技能、终端录像、种子问题或已有任务生成 Harbor 任务格式的 RL 环境，每个环境包含指令、起始工作区、参考解与验证器。内置 18 个研究配方（SWE-smith、Skill2Env、Tasksmith 等），支持质量检查循环与四类状态标签；环境可发布到 Hugging Face Hub 数据集与容器仓库。生成本身无需 Docker 或模型密钥，运行验证与 judge 需 Docker 与 ANTHROPIC_API_KEY，会产生模型费用；Tasksmith 与研究配方依赖 Modal 或 Daytona。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从仓库/agent 轨迹/技能/终端录像等 9 类输入生成 Harbor 格式 RL 环境
- 实现 18 个研究配方（SWE-smith、R2E-Gym、Skill2Env、Tasksmith 等）
- 质量检查循环输出 unverified/verified/needs_repair/blocked 四类标签
- 生成环境可发布为 HF 数据集并推送容器镜像（默认 cr.hf.co）

## 适用场景

- 为编码智能体的 RL 训练批量构造可验证任务
- 从 Claude Code/Codex 会话日志中抽取可复用训练任务
- 在 HF Hub 上发布与共享带验证器的任务数据集
- 对已合并 PR 生成带私有测试的评测环境

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L13: **Repo2RLEnv** generates RL environments in the Harbor task format
> L14: for training and evaluating coding agents.
> L117: Native pipelines that execute code use local Docker. Tasksmith and research

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/Repo2RLEnv 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 805 --> 928
    line [815, 819, 822, 825, 826, 830, 831, 852, 867, 870, 871, 875, 876, 878, 880, 881, 883, 896, 903, 907, 909, 911, 913, 915, 918, 918]
```

2026-12-02 815 → 2026-12-31 918（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0da446a8050b` · [字段定义](../../DATASET.md)*
