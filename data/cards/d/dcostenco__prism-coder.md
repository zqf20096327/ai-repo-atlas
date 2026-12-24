# dcostenco/prism-coder

⭐ 156 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/dcostenco/prism-coder) · [官网](https://synalux.ai/prism-mcp) · 个人维护

**为 AI 编码代理提供持久本地会话记忆的 MCP 服务器**

Prism Coder 是一个 MCP 服务器，为 Claude Code、Codex、Cursor 等已有 AI 编码代理接入跨会话持久记忆、知识图谱、技能注入与本地模型路由。`prism connect` 一条命令配置多个代理宿主；本地优先推理优先选择已安装的 Ollama/oMLX 模型，按可用内存与上下文决定路由，云端调用受订阅计划与设置约束；`prism savings` 以 token 计量本地替代的云用量。记忆、仪表盘与直接本地模型调用无需账号，托管本地推理需一次 Synalux 免费登录；云同步与团队功能随 Synalux 订阅提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话持久记忆，多个代理共享同一项目记忆与知识图谱
- 本地优先推理：自动选择 Ollama/oMLX 模型，按空闲内存与上下文路由
- `prism savings` 以 token 可审计计量本地服务省下的云用量
- 一条 `prism connect` 配置 Claude Code、Claude Desktop、Cursor、Gemini CLI、Codex

## 适用场景

- 让多个 AI 编码代理共享并恢复跨会话的项目记忆
- 长会话压缩后保持项目与对话上下文不丢失
- 优先用本地模型承接代理请求并统计省下的云 token

## 场景标签

`Agent 记忆` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L72: Prism is an MCP server: it adds memory, local model routing and skills to the
> L96: Prism Coder is an MCP server that gives Claude, Cursor, and other AI tools long-term memory that survives across se

## 星数曲线

```mermaid
xychart-beta
    title "dcostenco/prism-coder 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 155 --> 157
    line [156, 156]
```

2026-11-25 156 → 2026-12-24 156（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `a0eb1a172b0d` · [字段定义](../../DATASET.md)*
