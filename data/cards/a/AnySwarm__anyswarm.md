# AnySwarm/anyswarm

⭐ 23 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/AnySwarm/anyswarm) · [官网](https://anyswarm.github.io/anyswarm/) · 组织维护 · 中文 README

**多智能体编排的 TypeScript SDK 与 CLI**

用于构建多智能体系统的 TypeScript SDK 与 CLI：一个 Run 由一个 Host 负责授权、唤醒、执行容量、操作回执与清理，成员通过共享状态与 Medium 交互。SDK 按 build/run/analysis/adapters/process/codex/http/gateway 划分模块，输出可离线核验的运行记录（record），并提供路由评估脚本。主分支存在破坏性变更，旧版本需按迁移指南处理；Host 不能隔离任意 JavaScript 或 shell 命令，不可信任务需独立隔离部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Host 负责授权、唤醒、执行许可、操作回执与清理
- 运行记录可离线解码并核验不变量（openRecord）
- gateway 模块在多个 Run 间共享受限的进程内模型池
- 确定性示例无需模型凭据即可运行

## 适用场景

- 构建多个智能体响应共享状态的协作程序
- 离线解码并核验一次多智能体运行的记录
- 在多个 Run 间共享受限的模型调用池

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Build a team of agents that can react to shared state after setup returns. A Run has one Host responsible for author
> L36: |`/build`|Define the Program, its setup and optional online policy|
> L41: |`/codex`|Resume a read-only Codex thread per member, including change-driven activations|

## 星数曲线

```mermaid
xychart-beta
    title "AnySwarm/anyswarm 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2027-01-02"]
    y-axis "stars" 16 --> 24
    line [17, 23, 23]
```

2026-12-09 17 → 2027-01-02 23（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a9781938043d` · [字段定义](../../DATASET.md)*
