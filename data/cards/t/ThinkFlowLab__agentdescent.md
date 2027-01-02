# ThinkFlowLab/agentdescent

⭐ 219 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ThinkFlowLab/agentdescent) · [官网](https://thinkflowlab.github.io/agentdescent/) · 组织维护

**以梯度下降方式并行进化 agent 提示与技能的框架**

AgentDescent 将提示、技能库、agent 目录、agent 代码与宿主插件作为可优化参数：N 个 worker 并行异步提出 diff，单一聚合器在 git 版本化账本上做多文件合并，held-out 数据门控决定保留哪些改动。提供 Python 的 evolve() 接口、CLI（doctor/plan/start/apply 流程）与 MCP 服务器，可在 Claude Code、Codex、OpenCode 等宿主内调用。README 自述为研究参考实现而非生产系统，套件离线且确定性运行，pytest 无需 API key。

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

- N worker 并行提出 diff、单聚合器五阶段合并、held-out 门控保留机制
- 支持多文件技能库进化（--kind skill_library），非单一 prompt
- git 版本化账本，apply 前自动备份
- 内置离线确定性 demo，无需 API key 约 10 秒完成一次进化

## 适用场景

- 用自己的任务数据集自动优化 agent 的提示与技能文件
- 在 Claude Code/Codex 等宿主内以 MCP 工具驱动 agent 进化
- 对 prompt 优化算法做可复现的基准测量

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: > **Gradient descent — but the parameters are agents.** AgentDescent evolves
> L11: > kept. Use it from Python with one `evolve()` call, from the CLI, or from inside

## 星数曲线

```mermaid
xychart-beta
    title "ThinkFlowLab/agentdescent 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-14", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 216 --> 221
    line [217, 218, 217, 218, 219, 220, 219, 219]
```

2026-12-04 217 → 2027-01-02 219（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5acc6f85a1e2` · [字段定义](../../DATASET.md)*
