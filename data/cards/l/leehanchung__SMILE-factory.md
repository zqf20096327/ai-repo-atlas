# leehanchung/SMILE-factory

⭐ 106 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/leehanchung/SMILE-factory) · 个人维护

**合成数据与 Agent 训练评估的工厂式工作区**

该仓库定位为合成数据的 playground：生成深度研究任务（tools/datagen）、通过 agent 运行任务、对轨迹打分，并将信号回灌训练（RL/SFT）。全仓按八个分区组织，覆盖任务生成、BenchFlow 评估、共享 agent 循环库、搜索工具服务、LoRA/RL 训练配方、编排器与基础设施。README 主要展开 Delulu 部分：一个 Discord bot，将 Claude Code 任务派发到 Modal 一次性沙箱执行，会话可跨沙箱续接；bot 本身约 50MB 内存，仅在可运行 Docker 的主机上运行。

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

- 八分区结构：任务生成、评估、agent 循环、工具服务、RL/SFT 训练、编排、基础设施
- Delulu bot 将 Claude Code 派发到 Modal 一次性沙箱，凭据与会话状态持久化在 Modal Volume
- 线程内回复通过 claude --continue 自动续接同一会话
- bot 进程约 50MB 内存，Claude Code 执行全部在沙箱内完成

## 适用场景

- 在 Discord 中通过 @机器人派发 Claude Code 编码任务并跟踪结果
- 生成深度研究任务并用于 agent 的 RL/SFT 训练与评估
- 在低配服务器上托管只需 Python + Docker 的 bot 进程

## 场景标签

`编码 Agent` `微调` `强化学习` · 领域:编码与开发

## 证据(README 行号)

> L10: factory for **manufacturing synthetic data to push AI further** — generate tasks,
> L18: |Task generation|`tools/datagen`|synthetic deep-research task gen|
> L22: |RL training|`training/rl_deepresearch`|slime RL recipe|

## 星数曲线

```mermaid
xychart-beta
    title "leehanchung/SMILE-factory 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 105 --> 107
    line [106, 106]
```

2026-11-22 106 → 2026-12-21 106（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `06e83e2c0cbe` · [字段定义](../../DATASET.md)*
