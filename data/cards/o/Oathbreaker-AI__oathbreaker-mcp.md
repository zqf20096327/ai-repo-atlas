# Oathbreaker-AI/oathbreaker-mcp

⭐ 10 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Oathbreaker-AI/oathbreaker-mcp) · [官网](https://oathbreaker.ai/agents/mcp) · 组织维护

**让 MCP 客户端调用 Oathbreaker 无审查模型的安全研究 MCP server**

Oathbreaker 的 MCP server，提供 ask、list_models、get_balance 三个工具，使 Claude Code、Codex、Cursor、OpenCode 等 MCP 客户端能以第二模型形式调用其 abliterated GLM、DeepSeek、Kimi 模型，用途为自有系统安全研究、红队评测与创作写作。支持托管端点（Streamable HTTP，免安装）与本地 npx stdio 两种接入方式；调用按预付费额度以标准 token 费率计费，每 key 并发 ask 限 2 路。托管端为无状态 Cloudflare Worker 薄客户端，不存储日志。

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

- 提供 ask/list_models/get_balance 三个 MCP 工具
- 托管 HTTP 与本地 stdio（npx）两种接入方式
- OpenAI 兼容 REST API 端点 https://oathbreaker.ai/v1
- 托管端无数据库、不存储或记录请求

## 适用场景

- 在 Claude Code/Cursor 中以第二模型做安全研究与红队评测
- 对模型进行评测类 prompt 测试
- 创作或研究写作时的备用模型调用

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L5: Ask Oathbreaker's abliterated models (GLM-5.3, DeepSeek V4.1 Flash and Kimi K3.1 Pro) from Claude Code, Codex, Curso
> L7: - **Hosted:** `https://oathbreaker.ai/mcp` (Streamable HTTP). Nothing to install.
> L8: - **Local:** `npx -y oathbreaker-mcp` (stdio), for clients that start a command.

## 星数曲线

```mermaid
xychart-beta
    title "Oathbreaker-AI/oathbreaker-mcp 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-15", "2026-12-16", "2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 11
    line [3, 4, 6, 9, 10, 10]
```

2026-12-01 3 → 2026-12-30 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0d26ec615581` · [字段定义](../../DATASET.md)*
