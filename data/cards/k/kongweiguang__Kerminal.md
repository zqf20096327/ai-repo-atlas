# kongweiguang/Kerminal

⭐ 70 · Rust · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/kongweiguang/Kerminal) · 个人维护 · 中文 README

**面向运维开发者的原生 Rust 终端工作台，集终端、远程运维与 AI Agent**

基于 Rust + GPUI 构建的桌面终端应用，支持本地 shell、SSH、SFTP、嵌入式 RDP、Telnet 与串口会话的分屏与标签管理，提供容器（Docker/Podman/Compose）、tmux、端口转发与服务器监控等远程运维面板。AI 部分包括可启动 Codex、Claude Code、PI Agent 等 CLI 的 Agent 面板，以及面向外部 AI 客户端的 stdio/HTTP 双模式 MCP 服务器，可桥接 PTY、SSH、SFTP 等运行时工具。插件系统为零 WebView 的纯 GPUI 原生实现。安装包未签名/未公证，macOS 需手动移除隔离属性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多协议会话工作台：SSH/SFTP/嵌入式 RDP/Telnet/串口分屏与多窗口
- stdio 与 HTTP 双模式 MCP 服务器，向外部 AI 客户端暴露运行时工具目录
- 零 WebView 纯 GPUI 原生插件系统，含内置插件市场与 Rust SDK
- 六区可定制工具栏、TOML 配置与 XChaCha20-Poly1305 加密凭据库

## 适用场景

- 在分屏终端中同时管理 SSH 主机、串口设备与远程桌面
- 通过 SFTP 双面板和 ZMODEM 在本地与远程主机间传文件
- 让 Claude Code/Codex 等 AI 客户端经 MCP 调用容器、tmux、端口转发等运维操作
- 用 Rust SDK 开发继承主题的原生插件扩展主机类型与 MCP 工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Kerminal is a native desktop terminal workbench built with Rust, GPUI, and GPUI Kit. Run local shells, SSH, SFTP, e
> L79: - Launch **Codex**, **Claude Code**, **PI Agent**, or any custom CLI launcher right beside your active terminal.
> L85: - **Headless stdio (`kerminal-mcp`).** Bundled with the installer and launched directly by external MCP clients (Cl

## 星数曲线

```mermaid
xychart-beta
    title "kongweiguang/Kerminal 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 31 --> 73
    line [34, 35, 37, 41, 44, 45, 46, 47, 48, 50, 52, 53, 54, 59, 68, 70]
```

2026-12-02 34 → 2027-01-01 70（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8c5cd25356ad` · [字段定义](../../DATASET.md)*
