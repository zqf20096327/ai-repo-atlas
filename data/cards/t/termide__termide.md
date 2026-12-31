# termide/termide

⭐ 204 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/termide/termide) · [官网](https://termide.github.io) · 个人维护

**给桌面与服务器用户的零配置一体化终端工作区**

单一静态 Rust 二进制的 TUI 工作区，集成带 LSP 的代码编辑器、双栏文件管理器（SFTP/FTP/SMB/NFSv3）、终端、git 面板、数据库查看器、十六进制编辑器与资源监控。内置 coding agent：可接入任意 OpenAI 或 Anthropic 兼容端点，支持批准/自动模式、计划模式、子代理、MCP 服务器与 headless 脚本调用。未配置模型时 agent 保持关闭，其余功能可独立使用。支持 Linux/macOS/Windows 与 Termux，无遥测。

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

- 一个静态二进制集成编辑器/文件管理器/终端/git/数据库查看器，无运行时依赖
- 内置 coding agent：支持 OpenAI/Anthropic 兼容端点、MCP 服务器、子代理与 headless 模式
- SSH 断线后用 --detached/--attach 保持并恢复工作区
- 加密密码库（Argon2/X25519/XChaCha20-Poly1305）托管连接密码与 agent API key

## 适用场景

- 在服务器上通过 SSH 进行代码编辑、文件传输与 git 操作，断线不丢工作区
- 用本地模型让 agent 改代码，代码不出本机
- 用双栏面板在本地与远程主机间批量复制文件
- 在一个 TUI 里查看 SQLite/PostgreSQL/MySQL 数据

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: An all-in-one terminal workspace for your workstation and your servers: code editor with LSP, dual-pane file manager
> L121: **Do I have to use the AI agent?** No. No provider or model is set by default, so the agent does nothing and sends
> L76: - **Bring your own model** - Any OpenAI- or Anthropic-compatible endpoint: llama.cpp, Ollama, vLLM, omlx on your ma

## 星数曲线

```mermaid
xychart-beta
    title "termide/termide 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-31"]
    y-axis "stars" 190 --> 205
    line [191, 192, 193, 195, 196, 197, 199, 200, 201, 202, 203, 204, 204]
```

2026-12-02 191 → 2026-12-31 204（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2621b3f1d527` · [字段定义](../../DATASET.md)*
