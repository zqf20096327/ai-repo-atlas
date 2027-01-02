# kongweiguang/Kerminal

⭐ 73 · Rust · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/kongweiguang/Kerminal) · 个人维护 · 中文 README

**给开发者/运维的原生终端工作台：多协议连接加内置 AI Agent**

基于 Rust + GPUI 的原生桌面终端与远程工作台，零 WebView。支持本地 shell、SSH、SFTP、嵌入式 RDP、Telnet、串口会话，提供彩色标签组、嵌套分屏、多窗口、双栏 SFTP、Docker/Podman/Compose 与 tmux 管理、服务器监控和端口转发。AI 部分：Agent 面板可在终端旁启动 Codex、Claude Code、PI Agent 或自定义 CLI，并以 stdio（kerminal-mcp）与本地 HTTP 两种模式对外暴露 MCP 工具。通过 GitHub Releases 提供三平台安装包；插件系统为纯 GPUI 原生视图，带内置市场与 Rust SDK。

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

- 多协议会话：SSH/SFTP/嵌入式 RDP/Telnet/串口，彩色标签组与嵌套分屏
- Agent 面板旁路启动 Codex/Claude Code/PI Agent，会话可恢复与归档
- 双模 MCP：headless stdio 与桌面 HTTP 端点，供外部 AI 客户端调用运行时工具
- 零 WebView 纯 GPUI 插件系统，内置市场与纯 Rust 插件 SDK

## 适用场景

- 在一个窗口里管理多台服务器的 SSH 连接与分屏终端
- 通过 SFTP 在本地与远程之间传文件、远程管理容器和 tmux 会话
- 在终端旁边使用 Claude Code/Codex 等 AI Agent 并通过 MCP 暴露运行时操作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Kerminal is a native desktop terminal workbench built with Rust, GPUI, and GPUI Kit. Run local shells, SSH, SFTP, e
> L45: 4. **Use AI and extensions.** Launch Codex, Claude Code, or PI Agent beside your terminal from the Agent panel, cop
> L79: - Launch **Codex**, **Claude Code**, **PI Agent**, or any custom CLI launcher right beside your active terminal.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9983212012f9` · [字段定义](../../DATASET.md)*
