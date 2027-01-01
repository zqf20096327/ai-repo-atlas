# dcostenco/prism-coder

⭐ 156 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/dcostenco/prism-coder) · [官网](https://synalux.ai/prism-mcp) · 个人维护

**给 AI 编码代理提供本地持久会话记忆的 MCP 服务器**

以 MCP 服务器形式为 Claude Code、Cursor、Codex、Gemini CLI 等代理主机提供跨会话的项目记忆：交接笔记、会话台账、知识图谱与搜索，通过 prism connect 一条命令为多个主机完成配置。推理路由优先使用本地 Ollama/oMLX 模型（按已安装模型、可用内存与上下文选择），按计划与设置决定是否回退云端；记忆、仪表盘与本地模型直用无需账号与 API key，托管式本地推理需一次 Synalux 免费登录。提供 prism savings 统计本地 token 估算，并以对比表列出定价层级。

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

- 为多个代理主机共享同一份项目记忆，prism connect 一键配置
- 本地优先推理：按已装模型、空闲内存与上下文自动选择 Ollama/oMLX 模型
- prism savings / local_savings 查看本地调用份额与合格 token 估算
- 自带仪表盘支持模型选择、连接测试与图像模型配置

## 适用场景

- 让 Claude Code 与 Cursor 等工具共享同一份项目会话记忆
- 在本地机器上用已安装的 Ollama 模型承载代理的工具调用
- 统计与审查代理的本地/云端 token 使用情况

## 场景标签

`Agent 记忆` `知识图谱` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L69: Prism is an MCP server: it adds memory, local model routing and skills to the
> L93: Prism Coder is an MCP server that gives Claude, Cursor, and other AI tools long-term memory that survives across se

## 星数曲线

```mermaid
xychart-beta
    title "dcostenco/prism-coder 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 155 --> 157
    line [156, 156]
```

2026-12-02 156 → 2027-01-01 156（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `494075bfe79d` · [字段定义](../../DATASET.md)*
