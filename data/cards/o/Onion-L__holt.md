# Onion-L/holt

⭐ 23 · Rust · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Onion-L/holt) · [官网](http://holt.onionl.dev) · 个人维护

**本地桌面编程 Agent：崩溃可恢复、消息可回滚**

Rust 与 GPUI 构建的原生桌面编程 Agent。核心机制包括：进程被杀后自动恢复孤儿进程、向模型报告文件变更并续接当前 Turn；每次文件写入记录前后字节，可悬停任意历史消息回滚对话与文件。支持子 Agent 工作流编排（内嵌 QuickJS）、独立验证器的目标模式、定时任务、Git worktree 隔离会话、权限门控。仅本地运行，无云同步与遥测，数据存于 ~/.holt。需自行配置 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 崩溃后恢复孤儿进程并续接未完成 Turn
- 逐消息粒度的内容寻址检查点与即时回滚
- 内置 25+ 供应商接入与自带 API key 模式
- 基于内嵌 QuickJS 的多 Agent 工作流编排（DAG 画布）

## 适用场景

- 长时间运行的构建/重构任务中断后从断点续跑
- Agent 改坏代码时回滚到任意历史消息及其文件状态
- 在隔离 worktree 分支上让 Agent 自主探索修改

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A local coding agent that survives crashes and lets you rewind to any
> L26: - **One process.** No daemon, no CLI. A native desktop app that embeds its backend in-process over a typed memory-R
> L38: - **Provider mode & Bring your own keys** (`/provider`) — built-in support for 25+ providers (Anthropic, OpenAI, De

## 星数曲线

```mermaid
xychart-beta
    title "Onion-L/holt 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-22", "2026-12-24"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-25 21 → 2026-12-24 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0d8e61fdfc58` · [字段定义](../../DATASET.md)*
