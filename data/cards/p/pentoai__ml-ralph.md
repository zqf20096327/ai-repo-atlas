# pentoai/ml-ralph

⭐ 43 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/pentoai/ml-ralph) · 组织维护

**面向 ML 实验的自主研究循环：验证 agent 每个实验结果**

一个自主 ML 研究循环工具：在后台运行计划、执行、分析、经验提取的实验循环，并对每个结果自行评分、审查与门控。用户通过 CLI、MCP 服务器（可接入 Claude Code 等 MCP 客户端）或 TUI 三种入口操作同一组操作；运行以分离的后台进程持续进行。要求项目中提供 PRD、评估契约（evaluate.py 与 contract.json）与密封 holdout 才能完成一轮运行。研究本体由其派生的独立 Claude Code 会话执行，控制类命令在该会话内被拒绝。依赖 Bun、git、Python 与已认证的 Claude Code CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI / MCP 服务器 / TUI 三入口调用同一组操作，含 15 个 typed 工具
- 后台分离进程运行，状态与晋升记录存于项目外的 run store
- ml-ralph reproduce 在独立 worktree 中复验已记录评估的指标
- 支持双 worker 并行迭代、git tag ralph/best 晋升与 Optuna 数值扫参

## 适用场景

- 让 agent 自主跑 ML 实验并要求结果可复现后才晋升
- 为研究项目设置评估契约与 holdout 防止指标作弊
- 通过 MCP 让自己的 coding agent 代为配置和监控实验运行

## 场景标签

`编码 Agent` `MLOps` · 领域:编码与开发

## 证据(README 行号)

> L6: An autonomous ML research loop that does not take the agent's word for its results. ml-ralph runs the experiment loo
> L36: `ml-ralph mcp` is an MCP server on stdio, built on the MCP TypeScript SDK v2 (`@modelcontextprotocol/server`). It s
> L54: - Claude Code CLI, installed and authenticated (it is the research agent)

## 星数曲线

```mermaid
xychart-beta
    title "pentoai/ml-ralph 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-24"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 43]
```

2026-11-25 41 → 2026-12-24 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `90c930ea96db` · [字段定义](../../DATASET.md)*
