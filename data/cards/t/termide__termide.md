# termide/termide

⭐ 204 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/termide/termide) · [官网](https://termide.github.io) · 个人维护

**给开发者的一体化终端工作区：编辑器、文件管理、git、数据库与编程 agent 集于一体**

Rust 编写的零配置静态单二进制 TUI 应用，集成带 LSP 的代码编辑器、双栏 SFTP/FTP 文件管理器、终端、git 面板、数据库查看器与资源监视器。内置编程 agent：支持任意 OpenAI/Anthropic 兼容端点、MCP 服务器、逐工具权限确认与 checkpoint 回退，可经 Agent Client Protocol 运行 Claude Code、Codex、Gemini CLI；默认不配置模型时 agent 不启用，其余功能照常工作。无遥测，远程连接密码存于加密保险库。提供脚本、Homebrew、AUR、Nix、二进制与 .deb 安装方式。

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

- 单静态二进制集成编辑器/LSP、双栏文件管理、终端、git、数据库查看器
- 内置编程 agent：OpenAI/Anthropic 兼容端点、MCP、plan mode、子 agent、headless 运行
- --detached 分离实例在 SSH 断开后保持工作区运行
- 支持 Linux/macOS/Windows/Termux，无运行时依赖

## 适用场景

- 在服务器与工作站间用同一工具编辑代码并传输文件
- 在终端内调用本地或托管模型完成编码任务
- 通过 SFTP/SMB/NFS 管理远程主机文件与数据库数据

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: An all-in-one terminal workspace for your workstation and your servers: code editor with LSP, dual-pane file manager
> L76: - **Bring your own model** - Any OpenAI- or Anthropic-compatible endpoint: llama.cpp, Ollama, vLLM, omlx on your ma
> L121: **Do I have to use the AI agent?** No. No provider or model is set by default, so the agent does nothing and sends

## 星数曲线

```mermaid
xychart-beta
    title "termide/termide 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-28"]
    y-axis "stars" 189 --> 205
    line [190, 191, 192, 193, 195, 196, 197, 199, 200, 201, 202, 203, 204, 204]
```

2026-11-29 190 → 2026-12-28 204（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e63084afa69e` · [字段定义](../../DATASET.md)*
