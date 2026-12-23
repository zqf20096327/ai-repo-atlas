# ant-research/AntOmniEvo

⭐ 1,233 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/ant-research/AntOmniEvo) · 组织维护 · 中文 README

**面向 AI agent 系统的自动进化优化框架**

将系统的可调部分（技能、提示词、工作流配置、流水线代码）抽象为文件目录形式的 tunable artifacts，用户定义运行方式、评分器、数据与初始产物，框架运行并发进化循环：调度、预算、选择淘汰、持久化由框架控制，代码 agent Proposer 读取失败轨迹并改写文件生成新候选，最终输出可 diff、可审查的最优候选产物目录及变更归因。支持断点恢复，被优化系统本身不必含 LLM。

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

- 将优化对象抽象为文件目录，优化过程即文件编辑
- coding-agent Proposer 读取失败轨迹定位并改写文件
- CandidateStore 持久化候选与变更谱系，可中断恢复
- skills/ 提供按场景的 Agent Skills 辅助实验搭建

## 适用场景

- 自动优化 AI agent 的技能/记忆/系统提示词目录
- 迭代优化检索 DAG 等工作流配置与节点代码
- 对单文件算法做基于可重复评估的自动进化

## 场景标签

`提示工程` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **AntOmniEvo** is an auto-evolution framework with a strict division of labor: **you define your system's tunable ar
> L15: AntOmniEvo is an auto-evolution framework for AI agent systems. It treats your system's **tunable artifacts** (skil
> L37: **The framework controls** — it runs the evolution loop, and all the control and engineering work inside it: schedu

## 星数曲线

```mermaid
xychart-beta
    title "ant-research/AntOmniEvo 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1230 --> 1246
    line [1234, 1236, 1237, 1239, 1240, 1241, 1242, 1244, 1245, 1244, 1243, 1233, 1234, 1235, 1244, 1231, 1232, 1233, 1233]
```

2026-11-24 1,234 → 2026-12-23 1,233（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `5207b446f5a6` · [字段定义](../../DATASET.md)*
