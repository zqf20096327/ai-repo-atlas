# jin-bo/agentao

⭐ 317 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/jin-bo/agentao) · [官网](https://agentao.cn) · 个人维护 · 中文 README

**Python 本地优先的受治理 AI agent 运行时，可嵌入/CLI/ACP**

面向 Python 开发者的本地优先 agent 运行时，支持三种形态：以 Agentao 构造器嵌入宿主应用、以 CLI REPL 运行、以 ACP JSON-RPC 服务器提供完整 agent。三大支柱：权限治理（工具确认、四种权限模式、macOS sandbox-exec）、连接（MCP 三种传输、ACP、插件、hooks）、可观测（实时思考显示、LLM 全量日志、JSONL 会话重放）。SQLite 持久记忆含中文分词，技能可从 GitHub 安装。要求 Python 3.10+ 并显式配置 API 环境变量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种权限模式加 macOS sandbox-exec 的工具确认治理
- MCP（stdio/HTTP/SSE）与 ACP JSON-RPC 双协议支持
- SQLite 持久记忆（用户/项目双作用域，rjieba 中文分词）
- JSONL 会话录制与重放、多会话恢复/克隆

## 适用场景

- 在自己的 Python 应用里嵌入一个带权限控制的 agent
- 终端里用 CLI REPL 驱动本地编码/文件任务
- 需要审计每个 LLM 调用与工具调用记录的场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: > **Agentao** is a **Governed Agent Runtime** — a local-first, private-first, embeddable agent harness for Python h
> L86: |**Connectivity** (连接)|Agents must reach the world beyond training|MCP (stdio / Streamable HTTP / SSE) · ACP (full-
> L89: How this compares with the Claude Agent SDK, the OpenAI Agents SDK and Strands — and when one of those is the bette

## 星数曲线

```mermaid
xychart-beta
    title "jin-bo/agentao 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-20", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-08"]
    y-axis "stars" 309 --> 318
    line [310, 311, 312, 313, 314, 315, 316, 317, 317]
```

2026-11-08 310 → 2026-12-08 317（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `c0103aaf54a6` · [字段定义](../../DATASET.md)*
