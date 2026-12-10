# leehanchung/SMILE-factory

⭐ 106 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/leehanchung/SMILE-factory) · 个人维护

**合成数据与 RL 训练工厂：生成任务、跑 agent、评测并回喂训练**

一个合成数据实验场，按八个分区组织：深度研究任务生成、BenchFlow agentic 评测、共享 agent 循环库、搜索工具 HTTP 服务、slime RL 训练配方、LoRA+PEFT SFT 配方、Delulu 编排器与基础设施平台。主干链路为 datagen → eval → RL training，共享 libs/dr_agent。Delulu 是 Discord 机器人，把 Claude Code 任务派发到 Modal 临时沙箱执行，会话状态持久在 Modal Volume 上，机器人本体极轻量、仅需 Python+Docker 宿主。README 详述 Delulu 与 LoRA-Instruct 两个分区的部署步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 合成任务生成→评测→RL 训练的闭环主干链路
- Delulu：Discord 机器人派发 Claude Code 到 Modal 临时沙箱，支持 --continue 会话续接
- OAuth 凭证仅存于 Modal Secret 与 Volume，宿主机不落盘
- 含 LoRA+PEFT SFT 与 slime RL 两种训练配方

## 适用场景

- 搭建深度研究任务的合成数据生成与 agent 评测流水线
- 通过 Discord 让 Claude Code 在隔离沙箱中执行任务并续接会话
- 在消费级流程中对开源模型做 LoRA 指令微调实验

## 场景标签

`模型评测` `微调` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L10: factory for **manufacturing synthetic data to push AI further** — generate tasks,
> L22: |RL training|`training/rl_deepresearch`|slime RL recipe|
> L27: The deep-research loop is the spine: `data/datagen` → `eval` → `training/rl_deepresearch`,

## 星数曲线

```mermaid
xychart-beta
    title "leehanchung/SMILE-factory 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 105 --> 107
    line [106, 106]
```

2026-11-11 106 → 2026-12-10 106（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 low · 依据 README sha `0e67fd2d802f` · [字段定义](../../DATASET.md)*
