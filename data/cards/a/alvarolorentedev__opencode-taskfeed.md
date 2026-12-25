# alvarolorentedev/opencode-taskfeed

⭐ 4 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/alvarolorentedev/opencode-taskfeed) · [官网](https://www.npmjs.com/package/@alvarolorentedev/opencode-taskfeed) · 个人维护

**把 GitHub issue 转成 AI 编码 agent 任务并产出待审 PR 的 OpenCode 插件**

以 OpenCode 插件形式安装，读取打上 `agent-ready` 标签的 GitHub issue，将其排入任务队列，在独立 Git worktree 中调用用户已有的 OpenCode agent 执行，并以 draft PR 形式发布结果供人工审批。支持 `Depends on:` 声明的依赖队列、项目与全局并发限制、故障恢复命令、TUI/Desktop 看板视图，可选 Flowgraph 多 agent 工作流。轮询、调度与审批校验不消耗模型 token；需 OpenCode V2（2.3.x+）、Git 与 GitHub 凭据；手动合并为默认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 打标签的 GitHub issue 自动转为 agent 任务并在隔离 Git worktree 中执行
- 依赖感知队列（`Depends on: #12`）与全局/项目级并发限制
- issue 上发送 /taskfeed status/resume/retry 等命令进行恢复与取消
- TUI/Desktop 原生看板展示 queued/running/review/needs-attention/completed

## 适用场景

- 把已有 GitHub backlog 授权给编码 agent 批量处理
- 多个 agent 任务并行执行且互不产生 checkout 冲突
- 要求人工审查每个 agent 产出的 PR 后再合并

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Taskfeed is an open-source, native OpenCode plugin that turns authorized GitHub issues into scheduled agent jobs — w
> L42: - **Your agents, your rules.** Run an existing OpenCode agent or an optional Flowgraph multi-agent workflow. No pre
> L47: **No additional model API for orchestration.** Polling, scheduling, publication and approval validation use no mode

## 星数曲线

```mermaid
xychart-beta
    title "alvarolorentedev/opencode-taskfeed 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b29d80a7d9d7` · [字段定义](../../DATASET.md)*
