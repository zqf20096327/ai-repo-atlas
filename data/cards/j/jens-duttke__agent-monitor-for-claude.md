# jens-duttke/agent-monitor-for-claude

⭐ 25 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jens-duttke/agent-monitor-for-claude) · 个人维护

**本地桌面窗口：集中监控 Claude Code agent 的状态与成本**

面向在本地运行多个 Claude Code agent 的开发者的只读监控工具：读取 Claude Code 写入 ~/.claude/ 的会话文件与系统进程列表，按项目分组展示各 agent 的实时状态（工作中/等待用户/被权限阻塞/已完成）、估算美元成本、模型、负载曲线与未提交改动，并提供会话搜索、连接图、紧凑置顶条与一键聚焦窗口。Windows 提供单个签名可执行文件免安装运行；Linux 无预编译版本，需从源码运行且依赖 GTK/WebKit。默认不联网，仅在开启更新检查时产生网络连接。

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

- 按项目分组展示会话状态、估算成本（含子 agent 与网页搜索）、模型与主机
- 会话级 CPU/内存/GPU/IO 负载曲线与进程树、后台任务输出
- 连接图展示子 agent、workflow、工具调用与会话间消息
- 单可执行文件免安装、支持 WSL 会话与 13 种界面语言

## 适用场景

- 同时跑多个 Claude Code agent 时一眼看出哪个在等我审批或报错
- 按项目统计各会话的 token 花费与预算消耗
- 查看某 agent 占用的机器资源和后台进程
- 在紧凑置顶条上快速切回需要处理的会话窗口

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A local desktop window that shows every running Claude Code agent at a glance - grouped by project, with each agent'
> L121: Agent Monitor reads the session files Claude Code writes locally and the process list. See docs/how-it-works.md.
> L63: - Claude Code (this tool reads the session data it writes under `~/.claude/`)

## 星数曲线

```mermaid
xychart-beta
    title "jens-duttke/agent-monitor-for-claude 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-31"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-12-02 24 → 2026-12-31 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `d9322076eb23` · [字段定义](../../DATASET.md)*
