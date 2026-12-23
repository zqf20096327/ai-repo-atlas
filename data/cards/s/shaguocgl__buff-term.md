# shaguocgl/buff-term

⭐ 28 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/shaguocgl/buff-term) · [官网](https://buffterm.com) · 个人维护 · 中文 README

**给运维/开发者：自然语言管理服务器的 AI-first SSH 客户端与 MCP 服务器**

buffTerm 是基于 Tauri 2（Rust 后端）与 React 的桌面 SSH 客户端，内置自研 agent 编排层（SSE 流式解析→工具执行→结果回填），不依赖 LangChain/OpenAI Agents SDK/Vercel AI SDK 等框架，可接入任意 OpenAI 兼容模型。AI 可执行命令、读写文件、查询历史指标；同时作为 MCP 服务器把选定的主机暴露给 Codex、Claude Desktop 等外部 AI 工具。安全机制包括三级权限模式、危险命令拦截、AES-256-GCM 本地凭据加密、审计日志与输出脱敏。安装包未签名，首次启动需手动放行。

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

- 自研 agent 编排层，SSE 流式解析与工具调用循环无框架依赖
- 三级安全级别（全部审批/智能审批/允许全部）与危险命令拦截规则
- MCP 服务器模式：Streamable HTTP + JSON-RPC + token 认证，支持 token 轮换与撤销
- AI 巡检生成 Markdown 报告，智能守护支持客户端与服务端 systemd 两种模式

## 适用场景

- 通过自然语言检查服务器状态、排查问题、安装软件
- 把多台服务器安全地暴露给 Codex/Claude Desktop 等 AI 工具调用
- 服务器突发异常时本地或服务端守护并推送告警
- 多人协作运维中保留 AI 与人工操作的完整审计日志

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L19: buffTerm is an **AI-first SSH tool and MCP server**. It ships a **self-built AI agent orchestration layer** that wo
> L21: It also exposes multiple hosts as an MCP server for other AI tools to call, with security levels under your control
> L25: > 🤖 **The agent orchestration layer is entirely self-built**: the core tool-calling loop (SSE streaming parse → too

## 星数曲线

```mermaid
xychart-beta
    title "shaguocgl/buff-term 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-23"]
    y-axis "stars" 20 --> 29
    line [21, 22, 23, 24, 26, 27, 26, 27, 28, 28]
```

2026-11-24 21 → 2026-12-23 28（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `04ef4abf8f34` · [字段定义](../../DATASET.md)*
