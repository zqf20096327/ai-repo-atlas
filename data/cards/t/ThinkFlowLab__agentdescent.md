# ThinkFlowLab/agentdescent

⭐ 217 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ThinkFlowLab/agentdescent) · [官网](https://thinkflowlab.github.io/agentdescent/) · 组织维护

**并行自进化 agent 框架：以 diff 为梯度迭代提示词与技能**

面向构建与优化 agent 的开发者：以自身任务数据为输入，N 个 worker 并行提出对提示词、多文件技能库、agent 目录与 agent 代码的修改 diff，单一聚合线程做五阶段合并并提交到 git 版本化账本，由 held-out 门控决定保留。提供 Python `evolve()`、CLI（plan/evolve/status/apply）与 MCP 服务器三种使用方式，可嵌入 Claude Code、Codex 等宿主。README 自称研究参考实现而非生产系统；凭据从环境变量读取，apply 前先备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- N workers 并行提议 diff，聚合器合并、held-out 门控保留
- 演化对象含提示词、多文件技能库、agent 目录与代码
- Python `evolve()` / CLI / MCP 服务器三种使用方式
- 离线确定性 demo，无需 API key，约 10 秒完成

## 适用场景

- 用自己的任务数据集迭代优化 agent 的提示词与技能库
- 在 Claude Code 等 agent 宿主内调用演化能力
- 对演化算法做研究与基准测量（CITATION.cff、bench 数据）

## 场景标签

`Agent 框架` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: > **Gradient descent — but the parameters are agents.** AgentDescent evolves
> L11: > kept. Use it from Python with one `evolve()` call, from the CLI, or from inside

## 星数曲线

```mermaid
xychart-beta
    title "ThinkFlowLab/agentdescent 星数(近 14 点)"
    x-axis ["2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 202 --> 222
    line [203, 206, 211, 215, 219, 221, 220, 221, 219, 218, 219, 218, 217, 217]
```

2026-11-08 203 → 2026-12-05 217（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `15f9f0d1e70a` · [字段定义](../../DATASET.md)*
