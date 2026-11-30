# huggingface/legion

⭐ 107 · Python · 推送 2026-11-29 · [GitHub](https://github.com/huggingface/legion) · 组织维护

**在 Harbor 任务上运行多智能体协作团队的开源编排工具**

Legion（2026-11-24 前名为 Flock）协调多个智能体共同完成 Harbor 任务：每个智能体运行在自己的容器中，通过消息板共享发现并可使用共享服务；控制器负责启动智能体、维护会话并报告进度与模型用量。可在笔记本本地、Hugging Face Jobs 或 Slurm 上运行，通过 spec.yaml 配置模型端点、任务、智能体数量与指令，支持以 Python 函数形式添加工具。项目声明处于早期阶段，CLI、spec 格式与 API 可能在无弃用期的情况下发生破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个智能体独立容器运行，消息板共享发现
- 支持本地、Hugging Face Jobs、Slurm 三种执行方式
- 以 Python 函数定义自定义工具并在 spec 中选用
- 通过 Hugging Face 数据集发布自包含 Harbor 任务

## 适用场景

- 让多个智能体分工协作完成基准任务（如 escape-room、CIB）
- 在 HF Jobs 或 Slurm 集群上批量运行智能体试验
- 通过 HF 数据集发布并选用自定义任务环境

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Run collaborating teams of agents on Harbor tasks. Each agent works in its own
> L23: Legion coordinates Harbor agent trials, task environments, inference, and shared resources; the controller tracks s

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/legion 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 16 --> 115
    line [24, 79, 98, 103, 107]
```

2026-11-26 24 → 2026-11-30 107（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `8e3d9feabbb0` · [字段定义](../../DATASET.md)*
