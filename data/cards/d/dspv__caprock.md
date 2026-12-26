# dspv/caprock

⭐ 70 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/dspv/caprock) · [官网](https://caprock.dev) · 个人维护

**开发者在同一窗口并排运行和管理多个编码 Agent 的桌面应用**

Caprock 是 Apache-2.0 许可的开源桌面应用（macOS/Windows/Linux），将 Claude Code、Codex、OpenCode、Gemini CLI、Cursor 等编码 Agent 的会话集中到一个窗口：每个 Agent 占一个终端标签页，支持 git worktree 隔离、权限提示的跨设备审批（菜单栏/手机）、会话间任务移交、2nd Brain 决策记录、PR 检查与 Agent 花费追踪、按 API 牌价估算的仓库成本与套餐限额提醒，并提供 MCP 接口与 Claude Code 插件。会话数据默认留在本机，无账号与遥测；面向同时运行多个编码 Agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一窗口并排运行多个编码 Agent，含本机终端会话与跨计算机链接
- 权限提示可在应用、通知、菜单栏或手机端审批
- PR 从 Agent 到发布的追踪：CI 检查、Agent 花费、Fix CI with agent
- 成本按 API 牌价逐回合估算，含套餐限额预警与循环调用告警

## 适用场景

- 同时开多个编码 Agent 会话并统一查看谁在等待我审批
- 从手机或另一台电脑继续和监控本机/服务器上的 Agent 会话
- 按仓库和 PR 统计 Agent 花费并在套餐到期前收到提醒
- 把一个会话的任务移交给另一个 Agent 并保留决策记录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: ### All your coding agents in one window.
> L9: Works with **Claude Code, Codex, OpenCode, Gemini CLI, Cursor** and more.
> L187: > **TL;DR:** Caprock is a free, open-source desktop app that puts your Claude Code, Codex, OpenCode, Gemini CLI an

## 星数曲线

```mermaid
xychart-beta
    title "dspv/caprock 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-26"]
    y-axis "stars" 53 --> 71
    line [54, 57, 56, 59, 63, 64, 65, 66, 67, 68, 70, 70]
```

2026-11-27 54 → 2026-12-26 70（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `8e453754110e` · [字段定义](../../DATASET.md)*
