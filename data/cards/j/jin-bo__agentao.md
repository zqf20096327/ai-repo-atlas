# jin-bo/agentao

⭐ 317 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/jin-bo/agentao) · [官网](https://agentao.cn) · 个人维护 · 中文 README

**Python 可嵌入的本地优先治理型 agent 运行时**

面向 Python 宿主的 agent 运行时：可嵌入应用、作为 CLI REPL 或 ACP 服务器运行。内置工具确认与四种权限模式（read-only/workspace-write/full-access/plan）、macOS sandbox-exec、MCP（stdio/Streamable HTTP/SSE）与 ACP 协议、SQLite 持久记忆（含中文分词）、JSONL 会话回放与 LLM 日志。要求 Python 3.10+，启动需配置 OPENAI_API_KEY/BASE_URL/MODEL 三个环境变量，可通过 env 切换多家 provider。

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

- 四种权限模式 + 工具确认 + macOS sandbox-exec 的约束机制
- MCP（stdio/Streamable HTTP/SSE）与 ACP（全 agent JSON-RPC）双协议
- SQLite 持久记忆（用户/项目双作用域，rjieba 中文分词）
- JSONL 会话录制与 /sessions 恢复、克隆、/export 导出 Markdown

## 适用场景

- 在自己的 Python 应用中嵌入带权限控制的 agent
- 终端里通过 REPL 驱动 agent 处理本地项目任务
- 给 coding agent（Claude Code/Codex）提供嵌入集成手册
- 需要对 agent 会话做审计与回放的团队环境

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: > **Agentao** is a **Governed Agent Runtime** — a local-first, private-first, embeddable agent harness for Python h
> L86: |**Connectivity** (连接)|Agents must reach the world beyond training|MCP (stdio / Streamable HTTP / SSE) · ACP (full-
> L103: |**Embedding**|`Agentao(...)` constructor · `events()` stream · `active_permissions()` · capability injection · AC

## 星数曲线

```mermaid
xychart-beta
    title "jin-bo/agentao 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-21"]
    y-axis "stars" 313 --> 318
    line [314, 315, 316, 317, 317]
```

2026-11-22 314 → 2026-12-21 317（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `72eb1c2616a7` · [字段定义](../../DATASET.md)*
