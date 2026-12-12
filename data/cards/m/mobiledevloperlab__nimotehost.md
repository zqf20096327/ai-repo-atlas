# mobiledevloperlab/nimotehost

⭐ 3 · Go · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/mobiledevloperlab/nimotehost) · [官网](https://nimotecode.com/docs/host) · 个人维护 · 中文 README

**自托管主机端 companion：在服务器上保持 AI 编码 agent 会话持续运行**

NimoteHost 是 NimoteCode 的主机端配套程序，以独立 Go CLI 和 Fyne 桌面版运行于 Linux/macOS/Windows，在客户端断开后保持任务、终端与编码 agent 会话持续运行；用户通过 SSH 从手机等设备重连，查看进度、处理审批并继续工作。仅绑定 loopback、每个 RPC 请求需认证，无需 Nimote 账号或公共中继。Agent CLI（Codex、Claude Code、OpenCode）需单独安装；Host 重启不会恢复已中断的任务进程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 客户端断开后任务与会话持续运行，支持断线重连与审批处理
- 提供 rpc / rpc-stream / mcp 三种接口，MCP 默认只读、写需显式开启
- CLI 与桌面版（Overview/Sessions/Devices/Settings 四页面）共享同一 Go Host
- 支持 Codex、Claude Code、OpenCode 的终端适配器与结构化审批

## 适用场景

- 在远程主机上让编码 agent 长时间运行并从手机跟进进度
- 通过 SSH 审批 agent 的命令执行与文件修改
- 用桌面版管理本地后台服务与会话记录

## 场景标签

 · 领域:开发者工具/远程开发

## 证据(README 行号)

> L7:  The host-side companion to NimoteCode, keeping tasks, terminals and coding agent sessions running after clients dis
> L25: providing the task, terminal and coding agent backend for its Host workspace. It is
> L76: task processes. Install and configure SSH and Agent CLIs such as Codex, Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "mobiledevloperlab/nimotehost 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9e18f51cb47a` · [字段定义](../../DATASET.md)*
