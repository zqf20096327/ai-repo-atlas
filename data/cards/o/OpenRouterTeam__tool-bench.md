# OpenRouterTeam/tool-bench

⭐ 4 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/OpenRouterTeam/tool-bench) · 组织维护

**面向 agent 的大规模工具调用确定性基准（30 服务/1,595 MCP 工具）**

为配备超大工具集的 agent 提供基准测试：32 个 MCP 端点覆盖 30 个服务、1,595 个工具（约 72.7 万 token 的 schema），底层是 Rust 实现的确定性 mock API（逻辑时钟、种子 ID、请求日志）。150 个 Harbor 任务分六组，含单服务与跨服务任务；agent 结束后由离线 verifier 按任务契约检查最终状态并输出 reward 与 outcome_code。运行依赖 Harbor 0.23.0、Rust 1.99、Docker 与 jq。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,595 个工具/32 个 MCP 端点/30 个服务的确定性 mock 环境
- 150 个 Harbor 任务，含 route:named/kind/unnamed 路由标注
- 基于世界状态导出 sealed evidence 的离线 verifier 评分（reward/outcome_code）
- bench-report 支持多 arm 对比

## 适用场景

- 比较不同工具检索/路由方案在同一批任务上的表现
- 评估 agent 在千级工具集中能否选对工具且不误操作
- 复现带 context overflow 与完整性违规判定的工具调用评测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A benchmark for agents that are handed a very large tool set. The agent gets an
> L10: Whether the agent finds the right tools among 1,595 and finishes the work without
> L83: `tasks/` holds ordinary Harbor tasks; stock Harbor 0.23.0 runs and scores them.

## 星数曲线

```mermaid
xychart-beta
    title "OpenRouterTeam/tool-bench 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-19 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f81984f60432` · [字段定义](../../DATASET.md)*
