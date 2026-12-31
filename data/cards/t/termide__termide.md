# termide/termide

⭐ 204 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/termide/termide) · [官网](https://termide.github.io) · 组织维护

**给开发者的一体化终端工作台：编辑器、文件管理、git 与编码 Agent 集于单二进制**

用 Rust 编写的零配置静态二进制 TUI 工作台，集成带 LSP 的代码编辑器、双栏文件管理器（SFTP/FTP/SMB/NFSv3）、终端、git 面板、数据库查看器、hex 编辑器、资源监控与编码 Agent。Agent 部分支持任意 OpenAI 或 Anthropic 兼容端点（含本地 llama.cpp/Ollama/vLLM），逐工具调用需许可，提示词以明文文件可读可覆盖；未配置模型时 Agent 保持关闭，其余功能照常使用。提供安装脚本、Homebrew、AUR、Nix、.deb 与 Windows 安装器。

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

- 单静态二进制，无运行时依赖，支持 Linux/macOS/Windows/Termux
- 编码 Agent 支持任意 OpenAI/Anthropic 兼容端点与 MCP 服务器
- --detached 分离实例在 SSH 断开后保持工作区运行
- 支持通过 Agent Client Protocol 在面板内运行 Claude Code、Codex、Gemini CLI

## 适用场景

- 在 SSH 服务器上保持编辑器、shell 与任务跨断连存活
- 在单一 TUI 内完成代码编辑、文件传输、git 与数据库查看
- 通过本地模型端点让编码 Agent 在不外发代码的情况下改代码
- 在脚本与 CI 中以 --prompt/--output json 无头运行 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: An all-in-one terminal workspace for your workstation and your servers: code editor with LSP, dual-pane file manager
> L76: - **Bring your own model** - Any OpenAI- or Anthropic-compatible endpoint: llama.cpp, Ollama, vLLM, omlx on your ma
> L121: **Do I have to use the AI agent?** No. No provider or model is set by default, so the agent does nothing and sends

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d15d18551490` · [字段定义](../../DATASET.md)*
