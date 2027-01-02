# striderZA/tern-wingman

⭐ 4 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/striderZA/tern-wingman) · 个人维护

**Tern 内的 omp agent 任务看板：隔离执行、审查后再合并**

运行在 Tern 块中的任务看板：用户输入需求后，Coordinator 将其拆为任务，每个任务在独立 Tern 标签页与 git worktree 中运行一个 omp agent，由第二个 agent 审查，默认需用户批准才合并。提供任务分组过滤、plan.approve、时间/令牌限额、定时自动化等设置，状态保存在 ~/.tern-wingman。依赖 Tern 1.0.1+ 与 omp，仅支持 Windows x64 与 Linux x64，本地运行无托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个任务独立 omp agent、git worktree 与分支，不触碰用户 checkout
- 第二个 agent 审查，默认需人工批准后才合并
- Coordinator 作为完整 omp agent，可用自然语言完成配置
- 提供 doctor 自检、update 回滚与源码构建脚本

## 适用场景

- 并行派发多个编码任务而不手动逐个盯 agent
- 让 agent 产出经审查与检查通过后再合并进主干
- 用定时自动化每周检查依赖过期等例行事项

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A work board for omp agents, inside Tern
> L5:  Tern Wingman is a task board that lives in a Tern block. You type what needs doing and the board's Coordinator turn
> L11: Tern Wingman is **Tern-native and omp-only**: it needs Tern and omp, and starts no other agent program. It is a sep

## 星数曲线

```mermaid
xychart-beta
    title "striderZA/tern-wingman 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-27 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `50e55666af44` · [字段定义](../../DATASET.md)*
