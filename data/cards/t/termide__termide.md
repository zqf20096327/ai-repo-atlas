# termide/termide

⭐ 204 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/termide/termide) · [官网](https://termide.github.io) · 个人维护

**面向桌面与服务器用户的终端一体化工作区，内置编码 agent**

用 Rust 编写的单一静态二进制 TUI 应用，集成带 LSP 的代码编辑器、双栏文件管理器（SFTP/FTP/FTPS/SMB/NFSv3）、终端、git 面板、数据库查看器与编码 agent。Agent 部分默认关闭，需自行配置任意 OpenAI/Anthropic 兼容端点，每次工具调用需授权，支持 MCP 服务器、子代理与 headless 模式。通过 --detached 在 SSH 断开后保持工作区运行。无遥测、无运行时依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑器支持 23 种语言语法高亮、LSP 补全/跳转/重构与 DAP 调试
- 双栏文件管理器，远程文件系统经 SFTP/FTP/FTPS/SMB/NFSv3 访问
- 内置编码 agent：任意 OpenAI/Anthropic 兼容端点、MCP 服务器、子代理并行
- 一个静态二进制，覆盖 Linux/macOS/Windows/Termux，无运行时依赖

## 适用场景

- 在 SSH 服务器上保持编辑器、shell 与任务跨断连运行
- 在终端里一站式完成编辑、文件传输、git 操作与数据库查看
- 配置本地模型端点后让 agent 在本机改代码，代码不出机器
- 用 --prompt --output json 在脚本与 CI 中跑 headless agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: An all-in-one terminal workspace for your workstation and your servers: code editor with LSP, dual-pane file manager
> L33: |Built-in Coding Agent (local or hosted models)|✓|✗|plugin|✗|✗|
> L121: **Do I have to use the AI agent?** No. No provider or model is set by default, so the agent does nothing and sends

## 星数曲线

```mermaid
xychart-beta
    title "termide/termide 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 189 --> 205
    line [190, 191, 192, 193, 195, 196, 197, 199, 200, 201, 202, 203, 204, 204]
```

2026-11-27 190 → 2026-12-26 204（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5312c9d10b0a` · [字段定义](../../DATASET.md)*
