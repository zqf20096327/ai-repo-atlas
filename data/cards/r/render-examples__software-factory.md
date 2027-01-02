# render-examples/software-factory

⭐ 11 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/render-examples/software-factory) · 组织维护

**在 Render 上运行编码 agent 工作流的 GitHub 模板**

面向 Render 平台的 GitHub 原生编码 agent 模板：通过标签触发 Triage（读 issue、提问、起草规格）、Spec-to-PR（实现规格、运行验证、开草稿 PR）、PR Reviewer（运行验证命令并评审安全性/正确性/性能/测试）与 Autopilot 四个阶段。架构为单一 Render 项目：Gateway 验证 webhook、Workflows 执行持久任务并独占 GitHub 写权限、隔离 Sandbox 运行 agent、Postgres 记录只追加事件日志。凭证经代理下发不进入 Sandbox，部署需付费 Postgres，Sandbox 与模型用量单独计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个阶段：Triage、Spec-to-PR、PR Reviewer、Autopilot，标签即命令
- agent 在隔离 Sandbox VM 中运行，GitHub 写凭证不进入 Sandbox
- Postgres 只追加事件日志记录每次投递、任务与 agent 运行
- gateway 以 server-sent events 流式输出 agent 消息、工具调用与成本

## 适用场景

- 在 GitHub 仓库上用标签触发 issue 分诊与规格起草
- 让 agent 按批准的规格实现代码并开草稿 PR
- 对 PR 自动运行验证命令并做安全/正确性评审

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: software-factory is a GitHub-native coding agent template for Render. AI agents
> L28: - **Triage** reads the issue, the discussion, and the repository, then asks
> L122: The Blueprint creates a `software-factory` project with

## 星数曲线

```mermaid
xychart-beta
    title "render-examples/software-factory 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-21 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8311a40b2c0b` · [字段定义](../../DATASET.md)*
