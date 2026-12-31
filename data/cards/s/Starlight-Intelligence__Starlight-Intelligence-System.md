# Starlight-Intelligence/Starlight-Intelligence-System

⭐ 13 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Starlight-Intelligence/Starlight-Intelligence-System) · [官网](https://starlightintelligence.org/protocol) · 个人维护

**为多个 AI 编码工具提供共享持久记忆与治理的 MCP 服务器**

SIS 是一个跨工具共享的 AI 代理记忆与治理基底，分两层：SIP 开放协议（定义记忆、认证、MCP 注册等六层契约）与本仓库的参考实现（六个语义 vault、MCP 服务器、154 个 agent 定义、Estate Factory 编排模式）。通过 MCP 接入 Claude Code、Cursor、Codex、Gemini 等客户端，各工具读写同一份带溯源的记忆；内置 13 个 sis_* 工具、时间衰减与矛盾检测。安装需 Node 22/24，git clone 后 npm 构建并初始化 vault。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个语义 vault（JSONL）+ SQLite/FTS5 索引的持久记忆层
- MCP 服务器向各客户端统一暴露 13 个 sis_* 工具
- SIP 开放协议：文件契约、认证协议、MCP 注册标准等六层
- Estate Factory 模式用于 Mind/Mesh/Steward 多代理编队

## 适用场景

- 让 Claude Code、Cursor、Codex 等多个工具共享同一份项目记忆
- 为自建多代理系统寻求可 fork 的记忆与治理协议
- 对代理产物做溯源认证（Built on SIP）

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: Claude Code, Cursor, Codex, Gemini CLI, OpenCode, Antigravity — they all read from and write to the **same six seman
> L54: Starlight Intelligence System (SIS) is the **sovereign AI substrate** for memory, orchestration, skills, governance
> L106: Then add to your MCP config (Claude Code, Cursor, Codex, Gemini, etc.), pointing at the `dist/mcp-server.js` insid

## 星数曲线

```mermaid
xychart-beta
    title "Starlight-Intelligence/Starlight-Intelligence-System 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-31"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-02 12 → 2026-12-31 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bdf3b5da459a` · [字段定义](../../DATASET.md)*
