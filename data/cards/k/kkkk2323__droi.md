# kkkk2323/droi

⭐ 15 · Go · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/kkkk2323/droi) · [官网](https://github.com/kkkk2323/droi/releases/latest) · 个人维护

**为 Factory Droid 编码 agent 提供的原生桌面与 iPhone 客户端**

Droi 是 Factory Droid 编码 agent 的原生客户端，本身不含 agent 运行时，所有文件、shell 与 Git 操作均在 `droid daemon` 内执行，Droi 负责监督进程并渲染会话。功能包括统一会话与 Git Worktree 管理、流式回复与工具调用展示、会话级模型与自主性控制、QR 码配对的 iPhone 远程访问、自动记忆摘要（通过自身 MCP Server 注入），并可用 Go 库构建自定义发行版。桌面端基于 Go/MyGo 原生 UI，无 Electron 与 Node 运行时；依赖已安装并登录的 Droid CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨设备与多主机：QR 码配对 iPhone，或连接另一台机器上的 `droi host`
- 自动记忆：后台总结已完成会话并经 MCP Server 注入新会话
- 原生 MyGo UI：无 Electron、无 webview、运行时无 Node
- 可扩展 Go 库（pkg/droiapp、pkg/extension）支持自定义品牌与工具视图

## 适用场景

- 在一个窗口中集中查看和驱动 Factory Droid 的所有编码会话
- 在 iPhone 上远程继续桌面上的 agent 会话
- 在同一主机上管理多个 Factory 账号

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: A native macOS, Windows and iPhone client for the Factory Droid coding agent.
> L58: Droi adds no agent runtime of its own. All file, shell and Git work happens inside `droid daemon`; Droi supervises 

## 星数曲线

```mermaid
xychart-beta
    title "kkkk2323/droi 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `8f90152e63cf` · [字段定义](../../DATASET.md)*
