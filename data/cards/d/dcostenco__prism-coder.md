# dcostenco/prism-coder

⭐ 156 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/dcostenco/prism-coder) · [官网](https://synalux.ai/prism-mcp) · 个人维护

**为 AI 编码代理提供持久会话记忆的 MCP 服务器**

以 MCP 服务器形式运行，为 Claude Code、Cursor、Codex、Gemini CLI 等代理主机提供跨会话的项目记忆（交接笔记、会话台账、知识图谱与搜索）、按提示词触发的技能注入，以及本地模型路由：从已安装的 Ollama/oMLX 模型中按空闲内存与上下文自动选择，仅在计划与设置允许时才走云端。内存、仪表盘与本地模型直用无需账号与 API key；受管本地推理需一次性登录 Synalux 下载安全策略。本地免费，Pro/Team 为付费档。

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

- 一次 `prism connect` 为 Claude Code、Claude Desktop、Cursor、Gem CLI、Codex 统一配置
- 本地优先推理：按已装模型、空闲内存与上下文自动选择 Ollama/oMLX 模型
- `prism savings`/`local_savings` 查看本地调用占比与合格 token 估算
- 记忆与仪表盘离线可用，无需账号与 API key

## 适用场景

- 让多个编码代理共享同一份项目记忆与交接上下文
- 在本地运行模型路由以处理部分编码请求
- 查看哪些 token 由本地模型承担的用量统计

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L68: Prism is an MCP server: it adds memory, local model routing and skills to the
> L92: Prism Coder is an MCP server that gives Claude, Cursor, and other AI tools long-term memory that survives across se

## 星数曲线

```mermaid
xychart-beta
    title "dcostenco/prism-coder 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 155 --> 157
    line [156, 156]
```

2026-12-03 156 → 2027-01-02 156（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `716f37fae0e1` · [字段定义](../../DATASET.md)*
