# dcostenco/prism-coder

⭐ 156 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/dcostenco/prism-coder) · [官网](https://synalux.ai/prism-mcp) · 组织维护

**给 AI 编码 agent 提供跨会话持久记忆的本地优先 MCP 服务器**

Prism Coder 是一个 MCP 服务器，为 Claude Code、Claude Desktop、Cursor、Gemini CLI、Codex 等 agent 主机提供共享的持久项目记忆：交接笔记、会话账本、知识图谱与搜索，一条 `prism connect` 命令完成全部主机配置。推理路径本地优先：自动从已安装的 Ollama 或 oMLX 模型中按空闲内存与上下文选择，云端仅在计划与设置允许时启用；`prism savings` 以 token 计量本地处理量。本地记忆、仪表盘与本地模型直用无需账号和 API key，托管推理需一次性 Synalux 免费登录并下载安全策略。通过 npm 全局安装，本地免费，Pro/Team 为付费档。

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

- 跨 agent 共享会话记忆：交接、会话账本、知识图谱与搜索
- 本地优先路由：按已装模型、空闲内存与上下文自动选 Ollama/oMLX 模型
- 可审计的本地节省计量器（prism savings，按 token 报告）
- 本地请求经设备上安全策略检查，图片请求留在本地

## 适用场景

- 让多个编码 agent 共享同一份项目记忆与交接上下文
- 优先用本地模型跑 agent 请求以减少云端 token 消耗
- 重启后恢复项目现场（TODO、近期工作、交接笔记）

## 场景标签

`Agent 记忆` `知识图谱` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L71: Prism is an MCP server: it adds memory, local model routing and skills to the
> L95: Prism Coder is an MCP server that gives Claude, Cursor, and other AI tools long-term memory that survives across se
> L105: - **Local-first inference** — local Ollama models are selected automatically

## 星数曲线

```mermaid
xychart-beta
    title "dcostenco/prism-coder 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 155 --> 157
    line [156, 156]
```

2026-11-28 156 → 2026-12-27 156（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `fb67d2f7ecfb` · [字段定义](../../DATASET.md)*
