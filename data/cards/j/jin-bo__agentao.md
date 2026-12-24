# jin-bo/agentao

⭐ 318 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jin-bo/agentao) · [官网](https://agentao.cn) · 个人维护 · 中文 README

**给 Python 开发者的本地优先、可治理的 AI agent 运行时**

面向 Python 开发者的受治理 agent 运行时：可嵌入宿主应用（Agentao 构造器），也可作为 CLI/REPL 或 ACP 服务器运行。内置工具确认、四种权限模式、macOS sandbox-exec 沙箱、MCP 工具接入、Markdown 文件长期记忆、会话恢复与 JSONL 回放、技能自动发现与 GitHub 安装。要求 Python 3.10+，启动需配置 API key、base URL 与模型三个环境变量。0.5.x 起不再读取 memory.db，0.4.0 起 CLI 依赖移入 [cli] extra。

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

- 治理三支柱：工具确认、四种权限模式（read-only/workspace-write/full-access/plan）、macOS sandbox-exec
- 协议支持：MCP（stdio/Streamable HTTP/SSE）工具协议与 ACP（JSON-RPC）全 agent 协议
- Markdown 长期记忆、会话跨重启延续、JSONL 回放与 Markdown 导出
- 嵌入宿主：Agentao(...) 构造器、events() 流、active_permissions() 与 ACP Pydantic schemas

## 适用场景

- 在自己的 Python 应用中嵌入带权限治理的 agent 能力
- 在终端通过 CLI/REPL 驱动具备记忆与技能的 agent
- 通过 MCP 扩展 agent 可访问的工具，通过 ACP 对外暴露完整 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: > **Agentao** is a **Governed Agent Runtime** — a local-first, private-first, embeddable agent harness for Python h
> L88: |**Connectivity** (连接)|Agents must reach the world beyond training|MCP (stdio / Streamable HTTP / SSE) · ACP (full-
> L101: |**Protocols**|MCP (stdio / Streamable HTTP / SSE) for tools · ACP (stdio JSON-RPC) for full agents · plugin lifec

## 星数曲线

```mermaid
xychart-beta
    title "jin-bo/agentao 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-23", "2026-12-24"]
    y-axis "stars" 313 --> 319
    line [314, 315, 316, 317, 318, 318]
```

2026-11-25 314 → 2026-12-24 318（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `a158e51e9a00` · [字段定义](../../DATASET.md)*
