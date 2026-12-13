# ThinkFlowLab/agentdescent

⭐ 218 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/ThinkFlowLab/agentdescent) · [官网](https://thinkflowlab.github.io/agentdescent/) · 组织维护

**自进化 agent 优化框架：并行演化 prompts、skills 与 agent 代码**

AgentDescent 将梯度下降式的迭代用于 agent 自身参数：N 个 worker 并行对 prompts、多文件 skill 库、agent 目录与 agent 代码提出 diff，单个 aggregator 基于版本化 ledger 做五阶段合并，held-out 门控决定去留。可通过 Python `evolve()`、CLI 或 Claude Code 等 agent host 中的 MCP 使用；离线 demo 无需 API key。README 自述为研究参考实现而非生产系统，吞吐前提为待验证假设。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- diff 即梯度、aggregator 即优化器的并行异步演化循环
- 支持多文件 skill 库、agent 目录与 agent 代码的演化
- Python `evolve()`、CLI 与 MCP server 三种接入方式
- 离线确定性 demo：`agentdescent demo` 无需 API key，约 10 秒

## 适用场景

- 用自己的数据集演化优化 agent 的 prompts 和 skill 库
- 为已有 agent 代码做带 held-out 门控的迭代改进
- 在 Claude Code 等 host 中通过 MCP 调用演化工具

## 场景标签

`Agent 框架` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L8: > prompts, skills, agent directories, agent code and host plugins against your
> L11: > kept. Use it from Python with one `evolve()` call, from the CLI, or from inside
> L23: pip install "agentdescent[mcp]>=0.12.1"

## 星数曲线

```mermaid
xychart-beta
    title "ThinkFlowLab/agentdescent 星数(近 12 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-13"]
    y-axis "stars" 214 --> 222
    line [215, 219, 221, 220, 221, 219, 218, 219, 218, 217, 218, 218]
```

2026-11-14 215 → 2026-12-13 218（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `82c7e7ff3c97` · [字段定义](../../DATASET.md)*
