# zbndev/tidemark

⭐ 63 · Rust · MIT · 推送 2026-11-26 · [GitHub](https://github.com/zbndev/tidemark) · [官网](https://tidemark.zbndev.com) · 个人维护

**面向 Linux/Windows 用户的 AI 订阅与 API 配额用量追踪桌面应用**

Tidemark 是一个用 Rust 和 Slint 编写的桌面应用，追踪用户在 AI 订阅和 API 密钥上的用量限额：内置 58 个 provider，支持同一 provider 多账户、配额临近用尽与重置时的通知、历史用量图表。通过 provider 插件（.tidemark-provider 文件，含沙箱 Lua 转换）可添加列表外的服务。Linux 提供 tidemarkctl CLI 输出 JSON，内置 Waybar 输出；凭证保存在系统 keyring，无遥测。架构上窗口仅显示 D-Bus 守护进程发布的数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 58 个 provider 的用量读取，支持插件扩展列表外服务
- 多账户支持，每个账户独立卡片与历史用量图表
- tidemarkctl CLI 输出 JSON，内置 Waybar 面板模块
- 凭证存于系统 keyring（Secret Service/Credential Manager），无遥测

## 适用场景

- 在同一界面查看多个 AI 订阅和 API key 的剩余配额
- 在 Waybar 面板中显示当前配额状态并在不足时提醒
- 在脚本中用 guard 命令判断配额是否足够再执行任务

## 场景标签

 · 领域:AI 用量监控/桌面工具

## 证据(README 行号)

> L13: Tidemark is a desktop app for Linux and Windows that tracks the usage limits of your AI
> L16: - **58 providers,** with everything each one reports about your
> L110: On Linux, `tidemarkctl` talks to the same daemon the window does, so anything the interface

## 星数曲线

```mermaid
xychart-beta
    title "zbndev/tidemark 星数(近 2 点)"
    x-axis ["2026-10-27", "2026-11-29"]
    y-axis "stars" 62 --> 64
    line [63, 63]
```

2026-10-27 63 → 2026-11-29 63（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `70374ffae51c` · [字段定义](../../DATASET.md)*
