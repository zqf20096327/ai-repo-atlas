# kongweiguang/Kerminal

⭐ 47 · Rust · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/kongweiguang/Kerminal) · 个人维护

**给开发者和运维的原生终端工作台，集成 SSH/容器与 AI Agent 面板**

基于 Rust + GPUI 的零 WebView 桌面终端与远程工作台：支持本地 shell、SSH、SFTP、内嵌 RDP、Telnet 与串口会话的分屏、标签分组与多窗口；提供双栏 SFTP 传输、Docker/Podman/Compose 与 tmux 远程运维、服务器监控及内置编辑器。AI 相关机制为 Agent 面板（可在终端旁启动 Codex、Claude Code、PI Agent 或自定义 CLI）与双模式 MCP 服务（headless stdio 与桌面 HTTP），使外部 AI 客户端可调用终端、SSH、SFTP、容器等运行时工具；插件系统通过纯 GPUI 视图与隔离子进程运行时扩展主机类型、UI 与 MCP 工具。Windows/Linux/macOS 提供安装包，亦可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多协议会话工作台：SSH、SFTP、内嵌 RDP（IronRDP）、Telnet、串口
- 内置 AI Agent 面板与双模式 MCP 服务器（stdio/HTTP）
- Docker/Podman/Compose/tmux 远程运维与双栏 SFTP
- 零 WebView 纯 GPUI 插件系统与 Rust SDK

## 适用场景

- 在分屏终端中管理 SSH 主机、容器与端口转发
- 让 Claude Code/Codex 等 agent 通过 MCP 操作本地与远程运行时
- 通过 SFTP 工作台与 ZMODEM 在端点间传输文件
- 用 Rust 编写原生插件扩展主机类型与 MCP 工具

## 场景标签

 · 领域:开发者工具/终端与远程运维

## 证据(README 行号)

> L14: Kerminal is a native desktop terminal workbench built with Rust, GPUI, and GPUI Kit. Run local shells, SSH, SFTP, e
> L79: - Launch **Codex**, **Claude Code**, **PI Agent**, or any custom CLI launcher right beside your active terminal.
> L85: - **Headless stdio (`kerminal-mcp`).** Bundled with the installer and launched directly by external MCP clients (Cl

## 星数曲线

```mermaid
xychart-beta
    title "kongweiguang/Kerminal 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 33 --> 47
    line [34, 35, 37, 41, 44, 45, 46, 46]
```

2026-11-18 34 → 2026-12-17 46（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c9e9778c8cc6` · [字段定义](../../DATASET.md)*
