# agentclash/agentclash

⭐ 40 · Go · MIT · 推送 2026-12-09 · [GitHub](https://github.com/agentclash/agentclash) · [官网](https://www.agentclash.dev) · 组织维护

**面向工程团队的 AI agent 评测平台：任务评测、对比与回归门禁**

以 CLI 为入口的开源 agent 评测平台：用 YAML 格式的 challenge pack 定义任务、工具、沙箱、输入用例与评分规则，在隔离沙箱中运行多个 agent 候选并保留完整轨迹（模型调用、工具调用、命令、产物、replay、评分卡与失败分类），支持将失败固化为回归门禁接入 CI，并发布 GitHub Action。默认连接托管 API，也支持自托管（Go 后端 + Temporal worker + Next.js 前端）。主要面向发布 agent 产品的团队。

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

- YAML challenge pack 定义任务与评分规则，附 12 个示例包
- 每次运行保留模型/工具调用、沙箱命令、replay、scorecard 与失败分类
- 回归门禁：失败固化为永久检查并在 CI 中触发失败，提供 GitHub Action
- 通过 E2B/Firecracker microVM 隔离沙箱运行外部 agent 候选

## 适用场景

- 发布前对比多个 agent 候选在同一工作负载下的表现
- 把线上暴露的 agent 失败固化为回归检查并接入 CI 门禁
- 运行提示注入、密钥管理等安全类评测
- 为编码 agent 安装技能以操作 CLI 与撰写评测包

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Open-source AI-agent evaluation for real tasks. AgentClash helps teams find where agents break, replay the evidence,
> L16: AgentClash is built for teams shipping agents, not leaderboard demos. It runs agents against the same workload with
> L121: - **Agent harnesses** run external coding agents such as Claude Code, Codex, OpenClaw, and Hermes as first-class e

## 星数曲线

```mermaid
xychart-beta
    title "agentclash/agentclash 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-11"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-12-04 39 → 2026-12-11 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a17c8fd1957d` · [字段定义](../../DATASET.md)*
