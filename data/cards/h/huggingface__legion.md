# huggingface/legion

⭐ 126 · Python · 推送 2026-12-04 · [GitHub](https://github.com/huggingface/legion) · 组织维护

**多智能体协作编排工具：容器中运行协作 agent 团队**

由 Hugging Face 维护的 agent 编排工具，在 Harbor 任务上运行协作 agent 团队：每个 agent 运行在独立容器中，通过消息板共享发现或使用共享服务；控制器负责启动 agent、保持会话、跟踪状态与健康度并报告进度与模型用量。可在本机、HF Jobs 或 Slurm 上运行，接入 Hugging Face Inference Providers 或任意 OpenAI 兼容端点，工具以 Python 函数形式添加，任务以 HF 数据集形式发布，spec.yaml 配置模型端点、任务、agent 数量与指令。README 声明项目处于早期阶段，CLI/规范/API 可能无弃用期直接变更。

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

- 每个 agent 独立容器运行，消息板共享发现，控制器跟踪状态与用量
- 支持本机、Hugging Face Jobs、Slurm 三种执行方式
- 任意 OpenAI 兼容模型端点或 HF Inference Providers 接入
- Python 函数即工具，Harbor 任务以 HF 数据集发布并按 spec 选择

## 适用场景

- 运行多个 agent 分工协作完成基准任务（如逃逸室、迷宫搜索）
- 将 agent 执行从笔记本迁移到 HF Jobs 或 Slurm 集群
- 以消息板和共享仓库协调多 agent 的代码与发现共享

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Run collaborating teams of agents on Harbor tasks. Each agent works in its own
> L23: Legion coordinates Harbor agent trials, task environments, inference, and shared resources; the controller tracks s
> L11: Inference Providers or your own OpenAI-compatible model endpoint, and add tools

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/legion 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 14 --> 136
    line [24, 79, 98, 103, 107, 112, 118, 124, 126]
```

2026-11-26 24 → 2026-12-05 126（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `989202f86823` · [字段定义](../../DATASET.md)*
