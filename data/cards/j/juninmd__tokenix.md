# juninmd/tokenix

⭐ 16 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/juninmd/tokenix) · 个人维护

**给 AI 编码代理做本地代码索引与输出精简的 Rust CLI**

Rust 命令行工具，介于 AI 编码代理与代码仓库之间：本地 SQLite 按符号分块索引代码，基于 tree-sitter 构建符号图（PageRank、调用/被调用追踪、diff 影响面分析），并提供 534 个确定性过滤器裁剪构建/测试日志噪声。声明实测载荷缩减 40%–90%，错误时始终以退出码 0 放行。通过 install-hook 接入多种编码代理，或作为 MCP 服务器提供六个结构工具；凭据掩码与 SHA-256 信任门构成其安全机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 SQLite 代码索引与 tree-sitter 符号图（callers/callees/flow/blast）
- 534 个内置确定性输出过滤器，保留错误与退出码，剥离噪声日志
- 原生 hook 接入 Claude Code、OpenAI Codex、GitHub Copilot、Antigravity、OpenCode 及任意 MCP 客户端
- hook 与失败输出中的凭据掩码；仓库级过滤器经 SHA-256 信任门隔离

## 适用场景

- 让编码代理读大纲与符号图而非整文件，减少 token 消耗
- 推送前用 blast 分析 diff 触及的符号与调用链影响面
- 把 cargo test / terraform plan 等冗长命令输出裁剪后喂给代理
- 通过 MCP 客户端查询代码结构与调用关系图

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L27: > ⚡ **tokenix** is a high-performance Rust CLI that sits directly between your AI coding agent and your repository.
> L44: |In-flight credential masking on hooks and failure tees. Repo-controlled filters are isolated behind SHA-256 trust 
> L254: |**Any MCP client**|`tokenix mcp`|MCP server with six structure tools: `tokenix_symbols`, `tokenix_graph` (callers

## 星数曲线

```mermaid
xychart-beta
    title "juninmd/tokenix 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-02"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-04 15 → 2027-01-02 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f26e7585e018` · [字段定义](../../DATASET.md)*
