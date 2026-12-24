# dcostenco/prism-coder

⭐ 156 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/dcostenco/prism-coder) · [官网](https://synalux.ai/prism-mcp) · 个人维护

**为 AI 编码 agent 提供本地持久会话记忆的 MCP 服务器**

Prism Coder 是一个 MCP 服务器，为 Claude Code、Claude Desktop、Cursor、Gemini CLI、Codex 等已有 agent 添加跨会话的项目记忆：交接笔记、会话账本、知识图谱与搜索，`prism connect` 一条命令完成全部主机配置。推理本地优先：自动从已安装的 Ollama/oMLX 模型中按可用内存与上下文选取，计划允许时才回落云端；本地调用受 Synalux 下发的安全策略约束（哈希校验、离线可用），图像请求留在设备上。`prism savings` 以 token 计量本地节省量。记忆与仪表盘免费、无需账号；托管推理需一次免费 Synalux 登录，Pro/Team 为付费订阅。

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

- 多个 agent 共享同一份跨会话记忆，`prism connect` 一键配置 Claude Code、Cursor、Gemini CLI、Codex
- 本地优先推理：按已装模型、空闲内存与上下文自动选择 Ollama/oMLX 模型，云端仅按计划与设置回落
- 可审计的节省计量器 `prism savings`，只报 token 量并内联打印假设与低估项
- BYOM：可选任意 Ollama 模型以 Prism 自身上下文运行，支持代码、聊天与图像

## 适用场景

- 让多个 AI 编码工具共享同一项目的长期会话记忆
- 优先用本地模型服务 agent 请求并计量节省的云端 token
- 为 agent 按提示内容动态加载技能与规则注入

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L71: Prism is an MCP server: it adds memory, local model routing and skills to the
> L95: Prism Coder is an MCP server that gives Claude, Cursor, and other AI tools long-term memory that survives across se
> L97: **Memory, the dashboard and direct use of local models need no account and no API keys, and work offline.**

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `314fff52745b` · [字段定义](../../DATASET.md)*
