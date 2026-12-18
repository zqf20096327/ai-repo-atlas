# jin-bo/agentao

⭐ 317 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/jin-bo/agentao) · [官网](https://agentao.cn) · 个人维护 · 中文 README

**Python 嵌入式治理型 AI agent 运行时：权限、MCP、记忆、审计回放内置**

面向 Python 宿主的 agent 运行时，可嵌入应用，也可作为 CLI 或 ACP 服务器运行。治理机制包括工具确认、四种权限模式（read-only/workspace-write/full-access/plan）与 macOS sandbox-exec；协议层支持 MCP（stdio/Streamable HTTP/SSE）与 ACP；持久记忆基于 SQLite 并用 rjieba 做中文分词；会话逐轮保存，LLM 调用记录为 JSONL 可回放。要求 Python 3.10+，启动需配置 API key、base URL 与模型三个环境变量。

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

- 权限治理：工具确认与四种权限模式，macOS 支持 sandbox-exec
- MCP（stdio/Streamable HTTP/SSE）与 ACP（JSON-RPC）双协议支持
- SQLite 持久记忆（用户/项目双作用域），含中文分词 rjieba
- JSONL 会话录制与回放、全量 LLM 日志

## 适用场景

- 在自己的 Python 应用中嵌入一个有权限管控的 agent
- 在终端用 REPL/CLI 驱动 agent 完成代码与文件任务
- 需要会话恢复与审计回放的本地 agent 工作流

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: > **Agentao** is a **Governed Agent Runtime** — a local-first, private-first, embeddable agent harness for Python h
> L86: |**Connectivity** (连接)|Agents must reach the world beyond training|MCP (stdio / Streamable HTTP / SSE) · ACP (full-
> L89: How this compares with the Claude Agent SDK, the OpenAI Agents SDK and Strands — and when one of those is the bette

## 星数曲线

```mermaid
xychart-beta
    title "jin-bo/agentao 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-18"]
    y-axis "stars" 312 --> 318
    line [313, 314, 315, 316, 317, 317]
```

2026-11-19 313 → 2026-12-18 317（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ebd20adc6f28` · [字段定义](../../DATASET.md)*
