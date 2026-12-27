# PerryLink/dsh-checkpoint-rewind

⭐ 36 · JavaScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-checkpoint-rewind) · [官网](https://www.npmjs.com/package/dsh-checkpoint-rewind) · 个人维护 · 中文 README

**给 DeepSeek Harness 加检查点与 /rewind 回滚的插件**

面向 DeepSeek Harness 的社区插件（与 DeepSeek 官方无关），在每次变更工具执行前自动捕获工作区、配置、会话三态快照：git 目录优先用未引用 git 对象，非 git 目录降级为增量硬链接副本。提供 /checkpoint、/rewind、自动间隔快照、Web 设置页时间线与两两 diff；回滚经确认门并先创建守护检查点，通过官方 Session fork 原语分叉新子会话。要求 DSH 0.4.0-alpha 区间与 Node 24.x，纯 ESM、零原生依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次变更前自动捕获工作区/配置/会话三态快照，git 与增量副本双 provider
- 回滚经失败关闭确认门，先落守护检查点，可通过 guard id 撤销一次回滚
- 调用官方 Session.readonlyView().fork 分叉子会话，原会话历史零破坏
- Web UI 时间线面板提供两两 diff 与逐文件勾选恢复

## 适用场景

- Agent 会话内试错改坏了文件，一条 /rewind 回到基线
- 高风险改动前让 Agent 主动调用 checkpoint 工具留存快照
- 回退后想反悔时用守护检查点撤销这次回滚

## 场景标签

 · 领域:AI Agent 开发工具/插件

## 证据(README 行号)

> L24: `dsh-checkpoint-rewind` 为 DeepSeek Harness 提供**工作区、配置与会话三态统一检查点**。每次变更工具执行前自动捕获无副作用快照（优先使用 `git stash create` / `co
> L108: - **DeepSeek Harness**：`>=0.4.0-alpha.1 <0.5.0-0`（适配官方 `Session.readonlyView().fork` 与 `checkpoints` 会话投影）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-checkpoint-rewind 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-13", "2026-12-19", "2026-12-27"]
    y-axis "stars" 33 --> 36
    line [34, 35, 34, 35, 35]
```

2026-11-28 34 → 2026-12-27 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0e42f13f675f` · [字段定义](../../DATASET.md)*
