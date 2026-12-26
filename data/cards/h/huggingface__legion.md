# huggingface/legion

⭐ 185 · Python · 推送 2026-12-18 · [GitHub](https://github.com/huggingface/legion) · 组织维护

**多 agent 协同集群编排器：在容器中运行协作 agent 团队**

Legion 在 Harbor 任务上运行协作式 agent 集群：每个 agent 在独立容器中运行，通过消息板共享发现、使用共享服务；控制器负责启动 agent、维护会话、报告进度与模型用量。可从笔记本、Hugging Face Jobs 或 Slurm 运行，模型接入 HF Inference Providers 或 OpenAI 兼容端点，工具以 Python 函数形式添加，每个角色运行 Pi、Codex、Claude Code 或 Antigravity 等 harness。需 Python 3.12+、uv、Git，任务容器依赖 Rootless Podman 或 Docker Compose。README 声明项目处于早期阶段，CLI 与 API 可能在无弃用期的情况下破坏性变更。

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

- 每个 agent 运行在独立容器中，通过消息板共享发现
- 支持笔记本、Hugging Face Jobs、Slurm 三种运行方式
- 工具以 Python 函数添加，经 spec 配置 agent 数量、模型端点与角色
- 支持导出运行结果，在 Harbor viewer 浏览 prompt 与轨迹

## 适用场景

- 让多个 agent 分角色协作完成共享仓库中的编程任务
- 在 Slurm 集群或 HF Jobs 上批量运行 agent 评测试验
- 自建 Harbor 任务数据集并按 spec 选择任务运行集群

## 场景标签

`多智能体` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: Run collaborating swarms of agents on Harbor tasks. Each agent works in its own
> L21: Legion coordinates Harbor agent trials, task environments, inference, and shared resources; the controller tracks s

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/legion 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 69 --> 195
    line [79, 98, 103, 107, 112, 118, 124, 126, 129, 132, 134, 139, 140, 142, 144, 146, 159, 169, 171, 175, 177, 180, 184, 185]
```

2026-11-27 79 → 2026-12-26 185（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b9801ac4d867` · [字段定义](../../DATASET.md)*
