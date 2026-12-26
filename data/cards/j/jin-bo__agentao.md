# jin-bo/agentao

⭐ 318 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/jin-bo/agentao) · [官网](https://agentao.cn) · 个人维护 · 中文 README

**Python 开发者的本地优先受治理 agent 运行时**

一个可嵌入 Python 应用的 agent 运行时，也可作为 CLI（REPL）或 ACP 服务器运行。内置工具确认与四种权限模式（read-only/workspace-write/full-access/plan）、macOS sandbox-exec、MCP（stdio/Streamable HTTP/SSE）与 ACP 协议、Markdown 长期记忆、技能自动发现与 GitHub 安装、会话保存与 JSONL 重放。要求 Python 3.10+，启动需配置 OPENAI_API_KEY/OPENAI_BASE_URL/OPENAI_MODEL 三项环境变量；0.4–0.6 各版本有迁移说明。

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

- 四种权限模式、工具确认与 macOS sandbox-exec 的治理机制
- MCP 与 ACP 双协议支持，可嵌入应用或作为 CLI/ACP 服务器运行
- Markdown 长期记忆与跨会话摘要，JSONL 会话重放
- 支持 Anthropic/Gemini/DeepSeek 及任意 OpenAI 兼容 provider，可切换 API 格式

## 适用场景

- 在自己的 Python 应用中嵌入带权限控制的 agent 能力
- 在终端以 CLI REPL 方式驱动 agent 并保留可回放的会话记录
- 通过 MCP 接入外部工具并记录每次 LLM 调用日志

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: > **Agentao** is a **Governed Agent Runtime** — a local-first, private-first, embeddable agent harness for Python h
> L88: |**Connectivity** (连接)|Agents must reach the world beyond training|MCP (stdio / Streamable HTTP / SSE) · ACP (full-
> L116: **Required Python:** 3.10+. **Required env:** `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_MODEL` — all three, or 

## 星数曲线

```mermaid
xychart-beta
    title "jin-bo/agentao 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-07", "2026-12-23", "2026-12-26"]
    y-axis "stars" 314 --> 319
    line [315, 316, 317, 318, 318]
```

2026-11-27 315 → 2026-12-26 318（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c21e77c9505c` · [字段定义](../../DATASET.md)*
