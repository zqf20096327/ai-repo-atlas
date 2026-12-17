# huggingface/legion

⭐ 144 · Python · 推送 2026-12-15 · [GitHub](https://github.com/huggingface/legion) · 组织维护

**在容器中运行协作 agent 团队，执行 Harbor 任务并汇报进度**

Legion 是一个多 agent 协作编排 CLI：在 Harbor 任务上运行多角色 agent 团队，每个 agent 在各自容器中工作，通过消息板共享发现并使用共享服务；控制器负责启动 agent、维持会话、跟踪状态与健康度，并汇报进度与模型用量。可在笔记本、Hugging Face Jobs 或 Slurm 上运行；模型接入支持 Hugging Face Inference Providers 或自备 OpenAI 兼容端点；每个角色可运行 Pi、Codex、Claude Code 或 Antigravity 等 harness；工具以 Python 函数形式添加。项目处于早期阶段，CLI、spec 格式与 API 可能无弃用期直接破坏性变更，建议固定 commit。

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

- 多 agent 容器化协作，含消息板与共享服务机制
- 支持本地、Hugging Face Jobs 与 Slurm 三种执行方式
- 通过 spec 配置模型端点、任务、agent 数量与指令
- 以 Python 函数添加自定义工具并打包注入 agent

## 适用场景

- 在 45 个 AgentEscapeBench 房间上做串行/并行/团队评估
- 多 agent 通过共享仓库协作构建 Python 聊天机器人
- 将 Harbor 任务发布为 HF 数据集并直接编入团队 spec
- 用 Slurm 集群 profile 批量执行带矩阵覆盖的 sweep

## 场景标签

`多智能体` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: Run collaborating teams of agents on Harbor tasks. Each agent works in its own
> L21: Legion coordinates Harbor agent trials, task environments, inference, and shared resources; the controller tracks s

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/legion 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 12 --> 156
    line [24, 79, 98, 103, 107, 112, 118, 124, 126, 129, 132, 134, 139, 140, 142, 144, 144]
```

2026-11-26 24 → 2026-12-17 144（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `89102247ed57` · [字段定义](../../DATASET.md)*
