# hamza-gouda1/espial

⭐ 5 · Rust · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/hamza-gouda1/espial) · [官网](https://hamza-gouda1.github.io/#espial) · 个人维护

**Linux 桌面上统一监控多个 AI 订阅账户配额的工具**

由 Rust 编写的单二进制 CLI 与 systemd 守护进程，配合 GNOME Shell 顶栏扩展和 GTK4/Libadwaita 偏好设置窗口，实时显示 Codex、Antigravity、Claude、Z.ai (GLM) 各账户的 5 小时/每周配额余量、重置时间与用量预测。每个账户使用独立登录目录，不影响桌面应用的登录状态；数据以 0600 权限缓存，内置只读 MCP 服务器供 agent 查询额度。仅支持 GNOME 45–49 的 Linux 桌面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制 Rust CLI + systemd 守护进程 + GNOME Shell 顶栏扩展
- 每账户隔离登录（CODEX_HOME/CLAUDE_CONFIG_DIR/GNOME Keyring）
- 内置只读 stdio MCP 服务器，提供 get_quota 等只读工具
-  Gio.FileMonitor 读取缓存快照，UI 零轮询

## 适用场景

- 同时持有多个 AI 订阅账户时在一个面板查看配额
- 让 Claude Code 等 MCP 客户端查询当前额度余量
- GNOME 桌面顶栏常驻监控账户限流状态

## 场景标签

 · 领域:开发者工具/AI 账户管理

## 证据(README 行号)

> L12: Live quota monitor for every AI subscription account at once — **Codex**, **Antigravity**, **Claude**, and **Z.ai (
> L70: - **Agent-native MCP server (`espial mcp`):** Zero-dependency read-only stdio JSON-RPC 2.0 server with strict input
> L77: Espial includes a built-in stdio MCP server (`espial mcp`) so Claude Code, Codex, Cursor, Antigravity, and other MC

## 星数曲线

```mermaid
xychart-beta
    title "hamza-gouda1/espial 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-09", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-06 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d0efb66cc1b4` · [字段定义](../../DATASET.md)*
