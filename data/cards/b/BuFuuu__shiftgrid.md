# BuFuuu/shiftgrid

⭐ 53 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/BuFuuu/shiftgrid) · [官网](https://blog.shiftgrid.net/) · 个人维护

**渗透测试 agent 的任务编排 harness，人可全程监督**

一个面向渗透测试场景的开源 agent harness（MIT，Python 3.10+，无数据库无外部服务）：本地起两个端口，Web UI 给人类操作者、API 给 agent；agent 按 workflow.json 定义的阶段与检查清单工作，通过 focus/claim 机制避免重复劳动，每次提交携带观察记录、命令日志与 notes 更新，支持多 agent 并行与 planner/worker 角色分工。用户可随时切换 agent 或自己接手继续测试。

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

- Web UI（人）+ API（agent）同后端，agent 从 /api/v1/help 入手
- workflow.json 定义阶段/步骤，检查清单防止漏测
- observations、命令日志与 findings 提供全程可追溯性
- 可选 planner/worker 角色与三个现成 skill

## 适用场景

- 让多个 agent 按专业流程执行授权渗透测试项目
- 在测试过程中随时审计 agent 执行过的命令
- 团队协作中由 planner 规划、多个 worker 并行验证检查项

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L10: An open-source **harness** for agentic pentesting with human oversight. You point your agent (or agents) at shiftGR
> L55: shiftGRID runs on two local ports: a web UI for the human operator and an API for agents. Agents start at `/api/v1/

## 星数曲线

```mermaid
xychart-beta
    title "BuFuuu/shiftgrid 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 45 --> 54
    line [46, 48, 50, 52, 53, 53]
```

2026-12-13 46 → 2026-12-23 53（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1b883e44a6ef` · [字段定义](../../DATASET.md)*
