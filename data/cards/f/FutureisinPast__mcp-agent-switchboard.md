# FutureisinPast/mcp-agent-switchboard

⭐ 20 · Python · NOASSERTION · 推送 2026-11-20 · [GitHub](https://github.com/FutureisinPast/mcp-agent-switchboard) · 个人维护

**本地 MCP 中枢：让 Codex/Claude Code/Gemini 等编程助手互相协作**

一个本地运行的 MCP 服务器，把用户已在使用的编程助手（Codex、Claude Code、Gemini Hydrogen、Antigravity、VS Code）通过其现有 CLI 与 IDE 桥接连接起来：支持有界任务委派、独立测试包并行执行、跨模型辩论与评审、跨会话压缩上下文快照、按主题工作记忆与项目知识共享，并可选接入 Graphify 代码地图。状态存于本地 SQLite，复用已有订阅，无需 API key。局限：安装器为 Windows 优先，仅 Antigravity 有完整应用内往返，其余通过 CLI 或 inbox 文件送达。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MCP 服务器，连接多个编程助手 CLI/IDE 路由
- 跨模型辩论与 consult_decision 结构化决策管线
- token 压缩交接、上下文快照与工作记忆，SQLite 本地存储
- 无需 API key 与云中转，复用已有订阅

## 适用场景

- 让多个 AI 编程助手互相咨询与评审而不手动复制上下文
- 把低复杂度实现工作路由给外部模型做廉价分工
- 在多个助手会话间共享项目简报与经验教训

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Agent Switchboard is a **local MCP server** that connects your coding assistants through their existing CLIs and IDE
> L13: Modern AI coding workflows are fragmented. You might use **Codex** or **Claude Code** as the reasoning brain, **Gem
> L90: The broker is a dependency-free Python MCP server. Each assistant talks to it over stdio JSON-RPC; the broker keeps

## 星数曲线

```mermaid
xychart-beta
    title "FutureisinPast/mcp-agent-switchboard 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 20, 20]
```

2026-11-25 19 → 2026-12-24 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d7e06a93d081` · [字段定义](../../DATASET.md)*
