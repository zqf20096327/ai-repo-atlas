# LevRa7/remote-harness-mcp

⭐ 18 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/LevRa7/remote-harness-mcp) · 个人维护

**MCP 服务器：把 Gemini/ChatGPT/Claude 连到你设备的远程执行节点**

开源 Model Context Protocol 服务器，通过 SSE/Streamable HTTP 与 OAuth 2.1 PKCE 将 Gemini、ChatGPT、Claude（App 与网页，含免费账号）接入用户的 PC、服务器或 Android（Termux）设备，提供 38+ 工具：shell 命令、文件读写与批量编辑、git 状态查看、媒体读取、SQLite FTS5 文件检索、定时任务与文件分享。0.7.0 起节点经 Tailscale Funnel 自发布公网 HTTPS 地址，无需 VPS/域名/端口转发；默认仅绑定回环地址、强制 token/OAuth 认证，并提供 --folder/--no-shell/read_only/Docker 沙箱等受限模式。npm 包已弃用，建议自托管或使用 Rust 后继版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 38+ MCP 工具：shell 执行、文件读写/批量编辑、git 查看、媒体读取与 OCR、文件搜索
- 节点经 Tailscale Funnel 自发布公网地址，无需 VPS、域名或端口转发
- OAuth 2.1 PKCE S256 与 token 认证，支持 --folder/--no-shell/read_only/Docker 沙箱受限模式
- Android 手机/平板可在 Termux 中运行同一节点，支持移动端 Gemini 应用

## 适用场景

- 在手机聊天里让 AI 检查家里服务器进程、磁盘等状态
- 让 Gemini 拉取代码、跑测试并汇报失败原因
- 多台机器（含 Android 设备）注册为同一 AI 客户端的执行节点

## 场景标签

 · 领域:AI 工具接入/远程运维自动化

## 证据(README 行号)

> L3: > **An open-source MCP server that turns Gemini, ChatGPT, and Claude (App & Web — including free accounts!) from a c
> L22: **Remote Harness MCP** closes that gap. It is a free, open-source **Model Context Protocol (MCP)** server that conn
> L24: - runs shell commands and scripts (`python`, `powershell`, `bash`, `cmd`), builds and tests code;

## 星数曲线

```mermaid
xychart-beta
    title "LevRa7/remote-harness-mcp 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-14", "2026-12-27"]
    y-axis "stars" 11 --> 19
    line [12, 13, 15, 16, 17, 18, 18]
```

2026-11-28 12 → 2026-12-27 18（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `9f2782239dfc` · [字段定义](../../DATASET.md)*
