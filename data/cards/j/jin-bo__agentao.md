# jin-bo/agentao

⭐ 319 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/jin-bo/agentao) · [官网](https://agentao.cn) · 个人维护 · 中文 README

**Python 本地优先的治理型 Agent 运行时，可嵌入或作 CLI**

面向 Python 开发者的本地优先、可私有部署的 agent 运行时：提供 Agentao 构造器嵌入宿主应用，也提供 CLI REPL 与 ACP JSON-RPC 服务器形态。以权限模式（read-only/workspace-write/full-access/plan）、工具确认与 macOS sandbox 实现约束，通过 MCP（stdio/Streamable HTTP/SSE）与 ACP 连接工具与子 agent，内置 Markdown 长期记忆、技能发现、会话恢复与 JSONL 回放。要求 Python 3.10+，启动需配置 provider 的 API_KEY/BASE_URL/MODEL 三项环境变量。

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

- 嵌入式、CLI、ACP 服务器三种运行形态
- 四档权限模式与工具确认、macOS sandbox-exec 约束
- MCP 与 ACP 协议支持，JSONL 会话录制回放
- Markdown 长期记忆与跨会话摘要

## 适用场景

- 在自有 Python 应用中嵌入受权限治理的 agent
- 在终端以 REPL 方式驱动 agent 处理代码任务
- 需要本地审计回放每一步 LLM 与工具调用的场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: > **Agentao** is a **Governed Agent Runtime** — a local-first, private-first, embeddable agent harness for Python h
> L88: |**Connectivity** (连接)|Agents must reach the world beyond training|MCP (stdio / Streamable HTTP / SSE) · ACP (full-
> L105: |**Embedding**|`Agentao(...)` constructor · `events()` stream · `active_permissions()` · capability injection · AC

## 星数曲线

```mermaid
xychart-beta
    title "jin-bo/agentao 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 315 --> 320
    line [316, 317, 318, 319, 319]
```

2026-12-04 316 → 2027-01-02 319（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `ea72802c95d1` · [字段定义](../../DATASET.md)*
