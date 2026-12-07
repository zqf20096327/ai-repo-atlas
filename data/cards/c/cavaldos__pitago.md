# cavaldos/pitago

⭐ 40 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/cavaldos/pitago) · 个人维护

**pi AI 编码代理的终端 TUI 前端：聊天、会话与多提供商管理**

pitago 是 pi agent 的终端用户界面（tview/tcell 构建）：pi 以 `--mode rpc` 作为后端提供多提供商接入、工具、会话与上下文压缩，pitago 通过 JSONL 与之通信，提供聊天、模型切换、会话树导航、MCP 服务器管理、本地 shell 模式、鼠标交互与文本复制等界面能力。面向在终端使用 pi 的开发者，需安装 Go 工具链或通过安装脚本获取二进制；退出时只控制自身管理的 pi 进程，外部 pi 会话不受其控制。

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

- 经 JSONL 与 pi RPC 后端通信，支持模型切换、会话树与上下文压缩
- /mcp 管理界面：添加/移除 MCP 服务器、逐服务器登录与工具重连
- 本地 shell 模式：命令不经 pi 处理，支持持久会话与进程管理
- /quota 提供商配额面板（只读端点、90s 缓存）

## 适用场景

- 在终端里以图形化界面使用 pi 编码代理聊天与执行工具
- 管理多个 LLM 提供商的 API key 与订阅登录
- 回看和切换会话分支、恢复历史会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: _A polished Terminal User Interface (TUI) frontend for the `pi` agent, built with tview and tcell. `pi --mode rpc` 
> L79: |`/mcp`|MCP server manager: add/remove servers, per-server login, tools, reconnect, exposure, enable/disable|

## 星数曲线

```mermaid
xychart-beta
    title "cavaldos/pitago 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-25", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 28 --> 41
    line [29, 34, 35, 38, 39, 40, 40]
```

2026-11-07 29 → 2026-12-07 40（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2b1eaf5bc16f` · [字段定义](../../DATASET.md)*
