# kongweiguang/Kerminal

⭐ 70 · Rust · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/kongweiguang/Kerminal) · 个人维护 · 中文 README

**远程开发者的原生桌面终端：多协议会话+容器运维+AI Agent/MCP**

用 Rust + GPUI 构建的零 WebView 桌面终端与远程工作台：支持本地 shell、SSH、SFTP、内嵌 RDP、Telnet 与串口会话，配合彩色标签组、嵌套分屏与多窗口；提供双面板 SFTP、Docker/Podman/Compose 与 tmux 远程管理、服务器监控与端口转发。AI 部分包括可停靠的 Agent 面板（启动 Codex/Claude Code/PI Agent 等命令行工具）和面向外部客户端的 stdio/HTTP 双模式 MCP 服务器，暴露 PTY、SSH、SFTP、容器等运行时工具；扩展通过纯 GPUI 原生插件系统提供。安装包未签名，macOS 需手动解除隔离属性。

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

- 本地/SSH/RDP/串口多协议分屏终端，支持 ~/.ssh/config 导入
- 内嵌 IronRDP 原生 RDP（硬件 H.264、双向剪贴板与文件流）
- stdio + HTTP 双模式 MCP 服务器，暴露完整运行时工具目录
- 零 WebView 纯 GPUI 原生插件系统与内置扩展市场

## 适用场景

- 统一管理 SSH/SFTP/容器的远程开发与运维会话
- 在终端旁启动 Codex/Claude Code 等 AI 命令行代理
- 让外部 MCP 客户端调用本机的终端、文件与容器工具
- 用 Rust 编写跨平台原生插件扩展工作台

## 场景标签

 · 领域:开发者工具/终端与远程运维

## 证据(README 行号)

> L14: Kerminal is a native desktop terminal workbench built with Rust, GPUI, and GPUI Kit. Run local shells, SSH, SFTP, e
> L79: - Launch **Codex**, **Claude Code**, **PI Agent**, or any custom CLI launcher right beside your active terminal.
> L85: - **Headless stdio (`kerminal-mcp`).** Bundled with the installer and launched directly by external MCP clients (Cl

## 星数曲线

```mermaid
xychart-beta
    title "kongweiguang/Kerminal 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 31 --> 73
    line [34, 35, 37, 41, 44, 45, 46, 47, 48, 50, 52, 53, 54, 59, 68, 70, 70]
```

2026-12-03 34 → 2027-01-02 70（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `827954d1d676` · [字段定义](../../DATASET.md)*
