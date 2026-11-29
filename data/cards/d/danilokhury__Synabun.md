# danilokhury/Synabun

⭐ 76 · JavaScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/danilokhury/Synabun) · [官网](https://synabun.ai) · 个人维护

**本地持久记忆 MCP 服务器与自托管 AI 编码工作区**

以 npm 包分发的自托管工具：核心是一个 MCP 服务器，将 AI 编码工具的会话记忆存入本地单个 SQLite 文件，支持关键词与语义检索、修订历史、回收站与校验备份；附带 Neural Interface 本地 Web 界面（端口 3344），提供 3D 记忆地图、终端、文件浏览器、任务自动化与浏览器工具。可一键连接 Claude Code、Codex CLI、Gemini CLI、OpenCode，并通过配置片段接入任意 MCP 客户端；SynaBun Assistant 负责规划任务并分发给各编码 agent。不包含模型访问，需用户自备编码工具账号；无登录机制，需自行保护端口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆存于本地单个 SQLite 文件，无账号、无云服务、无 API key
- MCP 服务器提供 remember/recall/reflect/forget/restore 等记忆工具，任意 MCP 客户端可用
- Neural Interface 提供 3D 记忆地图与编码 agent 侧边面板
- 可选嵌入模型下载实现语义检索，未下载时退化为关键词检索

## 适用场景

- 让 Claude Code/Codex 等编码工具跨会话保留项目上下文
- 集中查看、编辑、删除 AI 工具记住的内容
- 用 Assistant 规划任务并分发给多个编码 agent 并行执行
- 在本地以模板和定时任务自动化重复工作

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: **SynaBun is an open-source, self-hosted AI workspace and persistent memory MCP server: SynaBun Assistant coordinat
> L22: `synabun` starts the app. `synabun mcp` is the MCP server on stdio, for any MCP client:
> L86: - **An MCP server.** It gives your AI tool the memory tools: `remember`, `recall`, `reflect`, `forget`, `restore` a

## 星数曲线

```mermaid
xychart-beta
    title "danilokhury/Synabun 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-11-12", "2026-11-13", "2026-11-28", "2026-11-29"]
    y-axis "stars" 69 --> 77
    line [70, 73, 75, 76, 76]
```

2026-10-27 70 → 2026-11-29 76（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `aeb0bf26cbc9` · [字段定义](../../DATASET.md)*
