# dcostenco/prism-coder

⭐ 156 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/dcostenco/prism-coder) · [官网](https://synalux.ai/prism-mcp) · 组织维护

**为 AI 编码 agent 提供持久本地记忆的 MCP 服务器**

Prism Coder 是一个 MCP 服务器，为 Claude Code、Cursor、Codex、Gemini CLI 等 agent 提供跨会话持久记忆：会话台账、知识图谱、交接笔记与搜索，一条 prism connect 命令完成全部接入。推理优先本地，从已安装的 Ollama/oMLX 模型中按空闲内存与上下文自动选择，仅在计划与设置允许时回落云端；prism savings 以 token 计量本地节省量。内存、仪表盘与直接使用本地模型无需账号与 API key，离线可用；托管本地推理需一次 Synalux 登录以获取安全策略。提供免费本地版与 Pro/Team 订阅。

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

- prism connect 一条命令为多个 agent 配置共享项目记忆
- 本地优先推理：按已装模型、空闲内存与上下文自动选择 Ollama/oMLX 模型
- prism savings 提供可审计的本地 token 节省计量
- 记忆与仪表盘无需账号和 API key，支持离线使用

## 适用场景

- 让 Claude Code 与 Cursor 跨会话保留项目上下文与交接笔记
- 用本地 Ollama 模型承接部分请求以减少云端 token 消耗
- 多个 agent 工具共享同一套项目记忆与设置

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L71: Prism is an MCP server: it adds memory, local model routing and skills to the
> L95: Prism Coder is an MCP server that gives Claude, Cursor, and other AI tools long-term memory that survives across se
> L29: - **Your own machine does the work first.** Prism picks a local Ollama or oMLX

## 星数曲线

```mermaid
xychart-beta
    title "dcostenco/prism-coder 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 155 --> 157
    line [156, 156]
```

2026-11-26 156 → 2026-12-25 156（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `56d534147fd4` · [字段定义](../../DATASET.md)*
