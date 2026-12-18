# termide/termide

⭐ 200 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/termide/termide) · [官网](https://termide.github.io) · 组织维护 · 中文 README

**开发者在终端中获得编辑器/文件管理/git/数据库与编码 Agent 的一体化工作区**

Rust 编写的静态单二进制 TUI 工作区，集成 LSP 代码编辑器、双栏文件管理器（SFTP/FTP/FTPS/SMB/NFSv3）、终端、git 面板、数据库查看器与密码保险库，支持 SSH 断线后保持会话的 detached 实例。内置编码 Agent 支持任意 OpenAI/Anthropic 兼容端点、MCP 服务器、子代理与无头模式运行；Agent 默认关闭，不配置模型时其余功能照常工作。提供 Linux/macOS/Windows 安装包、Homebrew、AUR、Nix 等多种分发方式。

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

- 单静态二进制，无运行时依赖，可在 Alpine、distroless 容器与 Termux 运行
- 编码 Agent 支持本地或托管模型端点、MCP 服务器与 Agent Client Protocol 接入外部代理
- Agent 的全部提示词以可读文件形式开放覆盖，密钥存于 Argon2/XChaCha20 加密保险库
- SSH 断线后工作区保活（--detached/--attach），15 种界面语言与 44 个主题

## 适用场景

- 在服务器上通过 SSH 进行代码编辑、文件传输与 git 操作且不惧断线
- 在终端 TUI 中使用本地或托管模型进行编码辅助
- 在同一界面查看 SQLite/PostgreSQL/MySQL 数据与远程文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: An all-in-one terminal workspace for your workstation and your servers: code editor with LSP, dual-pane file manager
> L76: - **Bring your own model** - Any OpenAI- or Anthropic-compatible endpoint: llama.cpp, Ollama, vLLM, omlx on your ma
> L121: **Do I have to use the AI agent?** No. No provider or model is set by default, so the agent does nothing and sends

## 星数曲线

```mermaid
xychart-beta
    title "termide/termide 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 188 --> 201
    line [189, 190, 191, 192, 193, 195, 196, 197, 199, 200]
```

2026-11-19 189 → 2026-12-18 200（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2327bf45b328` · [字段定义](../../DATASET.md)*
