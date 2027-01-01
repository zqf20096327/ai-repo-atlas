# PerryLink/dsh-checkpoint-rewind

⭐ 37 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-checkpoint-rewind) · [官网](https://www.npmjs.com/package/dsh-checkpoint-rewind) · 组织维护 · 中文 README

**给 DeepSeek Harness 用的三态检查点回滚插件**

为 DeepSeek Harness 提供工作区、配置、会话三态统一检查点的社区插件：每次变更工具执行前自动捕获无副作用快照（git stash create/commit-tree 优先，非 git 目录降级为硬链接增量 copy），/rewind 经确认门并先落守护检查点后按序恢复，并通过官方 Session.readonlyView().fork 分叉新子会话。要求 DSH >=0.4.0-rc.1 与 Node >=24.9.0，纯 ESM 无原生依赖，声明零网络权限。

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

- 工作区/配置/会话三态快照与一次性 /rewind 回滚
- 变更前自动捕获（fs/edit-intent、tools/pre-execute）与定时/每步自动快照
- 基于官方 Session.readonlyView().fork 的回合边界会话分叉，原会话记录零破坏
- Web UI Checkpoints 时间线提供两两 diff 与逐文件勾选恢复

## 适用场景

- Agent 会话内高风险改动前自动留检查点，出错后一条命令回退
- 回滚时不动 git HEAD 与提交历史，保留之后新建的文件
- 在 Web 设置页可视化对比检查点差异并挑选单个文件恢复

## 场景标签

 · 领域:AI Agent 开发工具

## 证据(README 行号)

> L10: *Unified checkpoints for DeepSeek Harness: session, workspace, and config three-state snapshots with one-shot rollb
> L28: `dsh-checkpoint-rewind` 为 DeepSeek Harness 提供**工作区、配置与会话三态统一检查点**。每次变更工具执行前自动捕获无副作用快照（优先使用 `git stash create` / `co
> L116: - **DeepSeek Harness**：`>=0.4.0-rc.1 <0.5.0-0`（适配官方 `Session.readonlyView().fork` 与 `checkpoints` 会话投影）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-checkpoint-rewind 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-19", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 33 --> 38
    line [35, 34, 35, 36, 37, 37]
```

2026-12-02 35 → 2027-01-01 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `4d837cd39f88` · [字段定义](../../DATASET.md)*
