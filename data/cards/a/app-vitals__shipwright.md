# app-vitals/shipwright

⭐ 19 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/app-vitals/shipwright) · [官网](https://shipwrightharness.com) · 组织维护

**基于 Claude Code 的自主编码工厂：规划→构建→评审流水线**

以 Claude Code 插件形式部署的自主编码系统：将功能想法依次经过 PRD 撰写、任务规划、执行构建、PR 评审与合并五个阶段，各阶段产出可被下一阶段消费的持久工件，任务存于可跨 agent 共享的任务队列。提供三种运行形态：Claude Code 内交互式插件、单容器 Docker 本地试用栈、通过 Helm 部署到 Kubernetes 的常驻 agent，并可接入 Slack。要求 Claude Code、Docker、gh、git、Bun 等前置条件。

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

- plan → build → review 五阶段工作流，每阶段输出持久工件
- 共享任务队列（task store），多 agent 可协同查询
- 五种斜杠命令：/shipwright:prd、plan-session、dev-task、review、merge
- 自建自用：仓库自身交付指标公开在 proof 站点

## 适用场景

- 在自己的仓库里让 agent 自主完成从想法到已评审 PR 的流程
- 团队通过 Kubernetes 部署常驻编码 agent
- 通过 Slack 与编码 agent 对话并接收 cron 通知
- 本地离线查看流水线指标仪表盘

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L12: **The open-source autonomous software factory for Claude Code.** A deployable cloud agent and the autonomous coding
> L69: - **The system** — the autonomous coding system, built on the Claude Code **`shipwright` plugin**: plan · build · r
> L83: ## Install the plugin

## 星数曲线

```mermaid
xychart-beta
    title "app-vitals/shipwright 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-17", "2026-12-21", "2026-12-23"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-11-24 16 → 2026-12-23 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `753ebd573256` · [字段定义](../../DATASET.md)*
