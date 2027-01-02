# inclusionAI/AntOmniEvo

⭐ 1,236 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/inclusionAI/AntOmniEvo) · 组织维护 · 中文 README

**面向 AI agent 系统的可调工件自动进化优化框架**

AntOmniEvo 将系统中可调部分（agent 技能目录、workflow 配置、单文件算法等）抽象为可调工件，用户定义 System、Evaluator、数据、工件 Schema 与初始工件，框架控制进化循环（调度、预算、选择淘汰、持久化、断点恢复），由编码 agent Proposer 读取失败轨迹并改写工件生成候选，最终输出带变更谱系的最优工件目录。被优化系统本身可不含 LLM，但提案方必须是 agent。自带场景化 Agent Skills 与论文实验资源仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可调工件抽象为文件目录，优化即文件编辑，输出可 diff 审查的工件
- 框架控制进化循环：调度、预算、选择淘汰与 CandidateStore 持久化、断点续跑
- 编码 agent Proposer 读取失败轨迹，编辑可定位到具体文件并留变更归因
- 自带 per-scenario Agent Skills 协助搭建实验并内置踩坑日志分诊

## 适用场景

- 自动优化 agent 的技能、系统提示与 harness 目录
- 优化 retrieval DAG 等 workflow 的配置与节点代码
- 对单文件算法按可重复评估目标做自动进化
- 需要每次修改可归因到失败证据的优化审计

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **AntOmniEvo** is an auto-evolution framework with a strict division of labor: **you define your system's tunable ar
> L15: AntOmniEvo is an auto-evolution framework for AI agent systems. It treats your system's **tunable artifacts** (skil
> L37: **The framework controls** — it runs the evolution loop, and all the control and engineering work inside it: schedu

## 星数曲线

```mermaid
xychart-beta
    title "inclusionAI/AntOmniEvo 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1231 --> 1237
    line [1232, 1233, 1236, 1236]
```

2026-12-25 1,232 → 2027-01-02 1,236（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4b8375e47227` · [字段定义](../../DATASET.md)*
