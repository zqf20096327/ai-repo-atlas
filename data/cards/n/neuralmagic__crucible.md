# neuralmagic/crucible

⭐ 30 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/neuralmagic/crucible) · [官网](https://neuralmagic.github.io/crucible/) · 组织维护

**以 Starlark 任务图运行 agent 工作流的引擎**

将 agent 工作流声明为 Starlark 编写的任务图，编译为静态计划后在单一 Git 工作区内按依赖顺序执行，支持路由分支、revise 循环与成本预算（usd 或时间）终止。任务可为 agent turn、命令、评估或决策；通过 task.Call()/Watch() 调用既有 CI（GitHub Actions、GitLab、Tekton）。配套 crucible-controller 控制面（Postgres、HTTP API、React UI、OIDC、Vault、MCP server）与桌面应用 Crucible Playbooks。用 Rust 编写，需从源码构建或下载发布二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Starlark 声明任务图，编译为静态 IR 计划执行
- 支持 revise 循环、looping block 与运行时决策分支
- budget.usd 成本预算作为一等内容，预算耗尽为终止态
- task.Call/Watch 接入 GitHub Actions、GitLab、Tekton 并在图中实时展示

## 适用场景

- 构建提出-评估-保留的自主研究优化循环（autoresearch playbook）
- 让 agent 打开 PR 并等待/读取既有 CI 的构建测试结果
- 在集群上以成本预算运行多任务 agent 工作流并跟踪支出

## 场景标签

`Agent 框架` `模型评测` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Crucible puts an agentic outer loop around the orchestration and CI you already run.**
> L8: task can be an agent turn, a command, an evaluation, or a decision that the engine owns.

## 星数曲线

```mermaid
xychart-beta
    title "neuralmagic/crucible 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 11 --> 31
    line [13, 12, 13, 27, 28, 29, 30, 30]
```

2026-11-28 13 → 2026-12-27 30（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d8e2ed165b97` · [字段定义](../../DATASET.md)*
