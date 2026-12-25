# XNCORP/XENIDE-HARNESS

⭐ 5 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/XNCORP/XENIDE-HARNESS) · 个人维护

**Windows 本地优先的 AI 编码桌面客户端：执行命令前先征得确认**

基于 Electron/React/TypeScript 的 Windows 桌面 AI 聊天客户端与编码 agent，直连 OpenAI/Anthropic API 端点或本地模型服务器（Ollama、LM Studio、vLLM）。内置 11 个 agent 工具（文件读写、命令执行、grep、web_fetch 等）、集成 IDE 工作区（文件树、Monaco 编辑器、diff 审查、PTY 终端、检查点/撤销）、MCP 外部工具接入与技能系统。提供 plan/ask/auto-edit/auto-all 四级权限模式控制命令执行；README 明确其命令策略非 OS 沙箱，发布二进制未签名，Release 目前仅打包 Windows x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 11 个内置 agent 工具与四级权限模式（plan/ask/auto-edit/auto-all）
- 集成 IDE 工作区：文件树、Monaco 编辑器、diff 审查、PTY 终端、检查点/撤销
- 支持 MCP stdio/HTTP 服务器与本地/全局技能目录（SKILL.md）
- 零遥测声明；API 密钥用 OS safeStorage（DPAPI）加密存储

## 适用场景

- 在 Windows 上通过本地模型服务器离线使用 AI 编码助手
- 让 agent 修改文件、跑命令但保持人工确认
- 接入自有 OpenAI 兼容端点或 MCP 工具扩展 agent 能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: XENIDE is a desktop AI chat client and coding agent for Windows built with Electron, React, and TypeScript. It conne
> L26: - **11 Built-in Agent Tools**: `read_file`, `write_file`, `edit_file`, `list_dir`, `run_command`, `grep`, `glob`, `
> L28: - **Model Context Protocol (MCP)**: Connect external MCP stdio or HTTP servers for extra tools.

## 星数曲线

```mermaid
xychart-beta
    title "XNCORP/XENIDE-HARNESS 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-25"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-19 4 → 2026-12-25 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0d428c2b3105` · [字段定义](../../DATASET.md)*
