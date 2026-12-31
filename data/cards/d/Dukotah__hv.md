# Dukotah/hv

⭐ 9 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Dukotah/hv) · 个人维护

**为 coding agent 用户提供统一终端收件箱与多会话管理**

面向在同一台机器上运行多个编码 agent CLI（如 Claude Code、Codex、Gemini CLI、Aider 等）的开发者。hv 以后台守护进程托管各 agent 的终端面板，按“谁在等待用户”排序呈现收件箱；窗口关闭、SSH 断开或重启后可恢复会话。提供桌面通知、多行粘贴保护、网格平铺视图，并可通过 CLI JSON 输出与 MCP 服务器供其他 agent 编排调用。需已安装至少一个 agent CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按等待状态排序的多 agent 收件箱与状态原因说明
- 守护进程托管面板，会话在窗口关闭/断连/重启后可恢复
- 提供 hv mcp 与 -json 命令供 agent 脚本化编排
- 原生支持 Windows/WSL/Linux/macOS（ConPTY）

## 适用场景

- 在同一终端集中管理并切换多个 coding agent 会话
- 远程 SSH 场景下让 agent 任务在断连后继续运行
- 让编排 agent 通过 MCP/JSON 接口查看并驱动其他 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: **hv is a terminal hypervisor built for coding agents** — Claude Code, Codex,
> L16: every agent on your machine, **ranked by who is waiting on you**, and runs them
> L107: and talk to them, and `hv mcp` exposes the same as an MCP server. See

## 星数曲线

```mermaid
xychart-beta
    title "Dukotah/hv 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 10
    line [4, 7, 8, 9, 9]
```

2026-12-18 4 → 2026-12-31 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9af92b194377` · [字段定义](../../DATASET.md)*
