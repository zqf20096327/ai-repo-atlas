# dcostenco/prism-coder

⭐ 156 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/dcostenco/prism-coder) · [官网](https://synalux.ai/prism-mcp) · 个人维护

**为 AI 编码 agent 提供跨会话持久记忆的 MCP 服务器**

一个 MCP 服务器，为 Claude Code、Claude Desktop、Cursor、Gemini CLI、Codex 等 agent 主机提供跨会话持久的项目记忆：交接笔记、会话台账、知识图谱与搜索，通过 prism connect 一条命令完成配置。本地优先：按已安装模型、空闲内存与上下文自动选择 Ollama 或 oMLX 本地模型，仅在计划与设置允许时走云端；prism savings 以 token 计量本地服务量。记忆、仪表盘与本地模型直接使用无需账号与 API key，可离线运行；托管本地推理需一次性 Synalux 登录以获取安全策略。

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

- 多个 agent 共享同一项目记忆，prism connect 一键配置所有主机
- 本地优先推理：按已安装模型、RAM 与上下文自动选择 Ollama/oMLX 模型
- prism savings 输出可审计的本地服务 token 计量（含假设与低计说明）
- 技能按提示内容加载，Claude Code 压缩上下文后重新注入保护规则

## 适用场景

- 在多个 AI 编码工具间延续同一项目的会话记忆
- 用本地模型承接部分推理以减少云端 token 消耗
- 审计本地与云端推理的使用情况

## 场景标签

`Agent 记忆` `知识图谱` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L71: Prism is an MCP server: it adds memory, local model routing and skills to the
> L95: Prism Coder is an MCP server that gives Claude, Cursor, and other AI tools long-term memory that survives across se

## 星数曲线

```mermaid
xychart-beta
    title "dcostenco/prism-coder 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 155 --> 157
    line [156, 156]
```

2026-11-23 156 → 2026-12-22 156（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `20568c97c630` · [字段定义](../../DATASET.md)*
