# jin-bo/agentao

⭐ 318 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jin-bo/agentao) · [官网](https://agentao.cn) · 个人维护 · 中文 README

**本地优先的可治理 AI agent 运行时，供 Python 应用嵌入**

面向 Python 宿主的嵌入式 agent 运行时，也可作为 CLI 或 ACP 服务器运行。内置工具确认与四种权限模式、macOS sandbox-exec 沙箱、MCP（stdio/HTTP/SSE）与 ACP 协议、Markdown 长期记忆、技能自动发现与 GitHub 安装、会话保存恢复及 JSONL 回放。安装仅需 pip，无数据库与云依赖；需配置环境变量指定模型提供商方可启动。文档提供双语开发者手册与站点 agentao.cn。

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

- 工具确认、四种权限模式与 macOS 沙箱的治理机制
- MCP（stdio/Streamable HTTP/SSE）与 ACP（JSON-RPC）协议支持
- Markdown 长期记忆、跨会话摘要与 JSONL 会话回放
- skills/ 自动发现，可通过 agentao skill install 从 GitHub 安装

## 适用场景

- 在 Python 应用中嵌入带权限控制与审计的 agent 能力
- 在终端以 CLI/REPL 方式驱动 agent 执行任务
- 通过 MCP 接入外部工具、以 ACP 暴露完整 agent
- 需要会话记录与回放以审查 agent 行为的场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: > **Agentao** is a **Governed Agent Runtime** — a local-first, private-first, embeddable agent harness for Python h
> L83: The name encodes the design: *Agent* (capability) + *Tao* (governance). Three pillars of a governed runtime:
> L88: |**Connectivity** (连接)|Agents must reach the world beyond training|MCP (stdio / Streamable HTTP / SSE) · ACP (full-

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `c77e054cf650` · [字段定义](../../DATASET.md)*
