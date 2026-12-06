# huggingface/legion

⭐ 129 · Python · 推送 2026-12-05 · [GitHub](https://github.com/huggingface/legion) · 组织维护

**为开发者在容器中编排多智能体协作团队执行 Harbor 任务**

Legion 在 Harbor 任务上运行协作的 agent 团队：每个 agent 运行于独立容器，配备消息板共享发现、共享服务协作等工具；控制器负责启动 agent、维持会话、跟踪状态与健康度，并报告进度与模型用量。可在笔记本、Hugging Face Jobs 或 Slurm 上运行，模型端点支持 Hugging Face Inference Providers 或任意 OpenAI 兼容端点，工具以 Python 函数形式添加，每个角色可运行 Pi、Codex、Claude Code 或 Antigravity 等 harness。原名为 Flock，2026-11-24 更名；README 声明处于早期阶段，CLI、spec 与 API 可能无弃用期地破坏性变更，建议固定 commit。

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

- 多 agent 各自容器运行，通过消息板与共享服务协作
- 支持笔记本、HF Jobs、Slurm 三种执行环境
- 模型端点支持 HF Inference Providers 或任意 OpenAI 兼容端点
- 自定义工具以 Python 函数编写并打包进 agent 指令

## 适用场景

- 编排多个 agent 协作求解 Harbor 基准任务
- 在 Slurm 集群或 HF Jobs 上批量运行 agent 试验
- 以消息板机制让不同角色的 agent 共享中间发现

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Run collaborating teams of agents on Harbor tasks. Each agent works in its own
> L10: Run from a laptop, on Hugging Face Jobs, or through Slurm. Use Hugging Face
> L12: as Python functions. Each role runs Pi, Codex, Claude Code or Antigravity

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/legion 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 14 --> 139
    line [24, 79, 98, 103, 107, 112, 118, 124, 126, 129]
```

2026-11-26 24 → 2026-12-06 129（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `72a70ad564dd` · [字段定义](../../DATASET.md)*
