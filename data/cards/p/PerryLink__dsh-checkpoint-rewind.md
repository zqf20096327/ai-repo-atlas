# PerryLink/dsh-checkpoint-rewind

⭐ 35 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-checkpoint-rewind) · [官网](https://www.npmjs.com/package/dsh-checkpoint-rewind) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供三态检查点与一条命令回滚的插件**

面向 DeepSeek Harness 的社区插件（Apache-2.0），在每次变更工具执行前自动捕获无副作用快照，同时记录工作区、配置与会话事件游标三个状态；快照优先使用未引用 git 对象，非 git 目录降级为硬链接增量副本。提供 /checkpoint、/rewind 斜杠命令与 checkpoint 模型工具，回滚前经确认门并生成守护检查点，会话回退通过官方 fork 原语分叉新子会话。要求 DSH 0.3.0-rc.4 版本区间与 Node 24.x，纯 ESM、无原生依赖。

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

- 工作区、配置、会话三态统一快照与单调短号回滚
- git 对象或硬链接增量副本的双 provider，无副作用捕获
- 回滚前守护检查点与失败关闭确认门
- Web UI 时间线面板提供两两 diff 与逐文件恢复

## 适用场景

- Agent 会话内高风险改动前自动留快照，出错后回退
- 回滚文件的同时从检查点边界分叉出新会话继续工作
- 在 Web 面板对比相邻检查点并挑选部分文件恢复

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: `dsh-checkpoint-rewind` 为 DeepSeek Harness 提供**工作区、配置与会话三态统一检查点**。每次变更工具执行前自动捕获无副作用快照（优先使用 `git stash create` / `co
> L106: - **DeepSeek Harness**：`>=0.3.0-rc.4 <0.4.0-0`（适配官方 `Session.readonlyView().fork` 与 `checkpoints` 会话投影）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-checkpoint-rewind 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-02", "2026-12-13", "2026-12-19", "2026-12-22"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 34, 35, 35]
```

2026-11-23 33 → 2026-12-22 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bc8cec69238c` · [字段定义](../../DATASET.md)*
