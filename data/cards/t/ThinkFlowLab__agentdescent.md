# ThinkFlowLab/agentdescent

⭐ 219 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ThinkFlowLab/agentdescent) · [官网](https://thinkflowlab.github.io/agentdescent/) · 组织维护

**并行自进化 agent 优化框架：用演化循环改进技能与提示词**

以「梯度下降类比」组织的 agent 自进化框架：N 个 worker 并行异步地针对用户自备样例提出编辑（diff 即梯度），聚合器将合并结果提交到 git 版本化账本，held-out 验证门决定保留项。演化对象覆盖多文件技能库、提示词、agent 目录、agent 代码与宿主插件。可经 Python 的 evolve() 调用、CLI 命令或嵌入 Claude Code 等宿主使用；凭据从环境变量读取，apply 前先备份。README 自述为研究参考实现而非生产系统，需 Python ≥3.10 支持 MCP 高级功能。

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

- N worker 并行 + 单聚合器的 diff 级合并管线，提交至 git 版本化账本
- 演化对象支持多文件技能库（不止单条 prompt）
- 提供离线确定性 demo（agentdescent demo，无需 API key）
- evolve() 三函数契约：跑任务、打分、失败时提议

## 适用场景

- 用自己的数据集迭代优化 agent 技能库与提示词
- 在 Claude Code 等宿主内调用演化能力
- 并行运行带成本上限与版本回滚的 prompt 优化实验

## 场景标签

`Agent 框架` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: > **Gradient descent — but the parameters are agents.** AgentDescent evolves
> L11: > kept. Use it from Python with one `evolve()` call, from the CLI, or from inside
> L119: A **research reference implementation**, not a production system. The novelty is

## 星数曲线

```mermaid
xychart-beta
    title "ThinkFlowLab/agentdescent 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-14", "2026-12-26", "2026-12-27"]
    y-axis "stars" 216 --> 220
    line [219, 218, 219, 218, 217, 218, 217, 218, 218]
```

2026-11-28 219 → 2026-12-27 218（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1f1d4ff404f3` · [字段定义](../../DATASET.md)*
