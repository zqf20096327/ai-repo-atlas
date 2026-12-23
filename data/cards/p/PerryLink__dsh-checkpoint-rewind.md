# PerryLink/dsh-checkpoint-rewind

⭐ 35 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-checkpoint-rewind) · [官网](https://www.npmjs.com/package/dsh-checkpoint-rewind) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供三态检查点与一次 /rewind 回滚的插件**

面向 DeepSeek Harness 的社区插件（与 DeepSeek 官方无关），在每次变更工具执行前自动捕获无副作用快照（优先 git 未引用对象，非 git 目录降级为硬链接增量副本），同时记录会话事件游标与配置状态；/rewind 经确认门并先落守护检查点后，按序恢复文件、写回配置，并用官方 Session.fork 原语分叉新子会话。要求 DSH 0.3.x 与 Node >=24.9.0，纯 ESM 无原生依赖，声明零网络权限。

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

- 工作区、配置、会话三态统一检查点，单调短号定位
- git/copy 双快照 provider，自动降级无需 git 仓库
- 会话回退基于官方 fork 原语，原会话历史零破坏
- Web UI 时间线面板提供两两 diff 与逐文件勾选恢复

## 适用场景

- Agent 会话内试错后一键回退到改动前基线
- 高风险改动前由模型主动创建带备注检查点
- 误操作后撤销回滚（guard 检查点机制）
- 在 Web 设置页可视化对比检查点差异

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: *Unified checkpoints for DeepSeek Harness: session, workspace, and config three-state snapshots with one-shot rollb
> L24: `dsh-checkpoint-rewind` 为 DeepSeek Harness 提供**工作区、配置与会话三态统一检查点**。每次变更工具执行前自动捕获无副作用快照（优先使用 `git stash create` / `co
> L108: - **DeepSeek Harness**：`>=0.3.0-rc.4 <0.4.0-0`（适配官方 `Session.readonlyView().fork` 与 `checkpoints` 会话投影）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-checkpoint-rewind 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-02", "2026-12-13", "2026-12-19", "2026-12-23"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 34, 35, 35]
```

2026-11-24 33 → 2026-12-23 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `426584b4ff15` · [字段定义](../../DATASET.md)*
