# bon5co/bermuda

⭐ 13 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bon5co/bermuda) · [官网](https://github.com/bon5co/bermuda#readme) · 个人维护

**给 Claude Code 类 agent 提供流程编排、定时任务与共享记录的调度层**

Bermuda 自述不是 agent，而是运行在 Herdr 应用之下的编排层：flows 将步骤拆为独立 agent 进程使跳步不可行，jobs 按 cron 无人值守运行提示与流程并在需要人工时挂起，claims 以租约避免资源争用，threads 记录变更事实，overwatch 在步骤失败时读取整个运行并决定 retry/goto/park/abort/continue。状态存于 ~/.bermuda 目录的普通 Markdown 文件，无配置文件与系统服务。安装需 Go 工具链与 Herdr 的 hc 命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- flows 将序列外置，每步为独立 agent 进程，支持断点恢复与有界重试
- jobs 按 cron 无人值守运行，需人工回答的运行被 park 而非丢弃
- A.LOG/IMPROVE/forum 以 Markdown 文件记录 agent 更新、错误与恢复经验
- overwatch 由独立模型读取整个运行状态做出失败处置决策，预算与超时可限

## 适用场景

- 让多个 agent 顺序执行任务且不可跳步、失败可恢复
- 夜间定时运行提示或流程无人值守
- 多 agent 共享浏览器等资源时的租约协调
- 沉淀 agent 的错误与恢复经验供后续任务检索

## 场景标签

`多智能体` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L75: Bermuda is not an agent. It is the layer beneath whatever agent you already run
> L76: in the Herdr app (herdr.dev): a scheduler, a sequencer, and a
> L90: - **The Herdr app**, with its `hc` command on your `PATH`. `hc` is herdr-core,

## 星数曲线

```mermaid
xychart-beta
    title "bon5co/bermuda 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `528652bd6ff9` · [字段定义](../../DATASET.md)*
