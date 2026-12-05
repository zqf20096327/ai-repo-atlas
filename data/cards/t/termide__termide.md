# termide/termide

⭐ 193 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/termide/termide) · [官网](https://termide.github.io) · 组织维护

**给开发者的终端一体化工作台：编辑器/文件/git/数据库/编码 Agent 合一**

单个 Rust 静态二进制实现的终端 TUI 工作台，整合带 LSP 的代码编辑器、双栏文件管理器（SFTP/FTP/FTPS/SMB/NFSv3）、PTY 终端、git 面板、数据库查看器（SQLite/PostgreSQL/MySQL）、Hex 编辑器、资源监控与 detached 会话保持。内含编码 Agent：可接任意 OpenAI/Anthropic 兼容端点，按工具调用授权、支持 plan 模式、子代理、MCP 服务器与 headless 脚本模式；未配置模型时 Agent 关闭，其余功能独立可用。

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

- 编码 Agent 支持任意 OpenAI/Anthropic 兼容端点及本地 llama.cpp/Ollama/vLLM
- 通过 ACP 在同一面板运行 Claude Code、Codex、Gemini CLI
- 双栏文件管理器含 SFTP/FTP 等纯 Rust 远程文件系统与加密密码库
- termide --detached 保持会话在 SSH 断开后存活；支持 headless CI 运行 Agent

## 适用场景

- 在 SSH 服务器上获得编辑器/终端/文件传输/数据库查看合一的工作环境
- 在终端里调用本地或托管模型让 Agent 修改代码
- 用 headless 模式在脚本和 CI 中运行编码 Agent
- 替代分散的 tmux/文件传输/git 工具组合做日常开发

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: An all-in-one terminal workspace for your workstation and your servers: code editor with LSP, dual-pane file manager
> L74: ### Coding agent
> L121: **Do I have to use the AI agent?** No. No provider or model is set by default, so the agent does nothing and sends

## 星数曲线

```mermaid
xychart-beta
    title "termide/termide 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-18", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 179 --> 194
    line [183, 180, 185, 187, 188, 189, 190, 191, 192, 193, 193]
```

2026-11-02 183 → 2026-12-05 193（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `fc9bbbcd8a05` · [字段定义](../../DATASET.md)*
