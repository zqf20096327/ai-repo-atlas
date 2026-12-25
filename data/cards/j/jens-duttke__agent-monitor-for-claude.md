# jens-duttke/agent-monitor-for-claude

⭐ 25 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jens-duttke/agent-monitor-for-claude) · 个人维护 · 中文 README

**给 Claude Code 用户本地查看所有运行中 agent 状态与成本的桌面监视器**

本地 Windows/Linux 桌面窗口，读取 Claude Code 写入 ~/.claude/ 的会话文件与系统进程列表，按项目分组展示每个 agent 的实时状态（working/waiting/blocked/finished）、估算成本、模型、主机与上下文，支持一键聚焦会话窗口。附加功能包括连接图（subagent/工具调用/进程）、CPU/内存/GPU 负载曲线、全文搜索、compact 置顶条与 13 种语言界面。只读、完全离线，除可选更新检查外无网络连接。Windows 提供单个可执行文件免安装，Linux 从源码运行。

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

- 读取本地会话文件与进程列表，只读且默认无网络连接
- 按 Needs you/Stopped/Running 分组展示 agent 状态、成本与 prompt cache 倒计时
- 连接图展示 subagent、工作流、进程与工具调用关系
- 负载视图显示每个会话进程树的 CPU/内存/GPU/IO 曲线

## 适用场景

- 同时跑多个 Claude Code agent 时统一查看哪些会话在等我处理
- 跟踪各会话的估算成本与预算消耗
- 查看某个 agent 的工具调用、改动文件与运行负载

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A local desktop window that shows every running Claude Code agent at a glance - grouped by project, with each agent'
> L121: Agent Monitor reads the session files Claude Code writes locally and the process list. See docs/how-it-works.md.
> L125: No network connections unless you turn on the update check, no credentials, no telemetry. Apart from a session del

## 星数曲线

```mermaid
xychart-beta
    title "jens-duttke/agent-monitor-for-claude 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-25"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-26 24 → 2026-12-25 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `829658afbe84` · [字段定义](../../DATASET.md)*
