# Dpro-at/Girru

⭐ 1,918 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Dpro-at/Girru) · [官网](https://girru.dev) · 个人维护

**开源 AI 桌面工作区：多 Agent 协作、共享记忆与本地模型运行**

跨平台桌面应用，将 AI Agent、项目、工具与多台计算机组织进一个工作区：可按专业/性格/工具/模型创建多个 Agent 并分部门协作，通过本地协调 Agent 分派任务；核心是本地运行的统一项目记忆系统，用 qwen3-embedding:0.6b 做混合检索，并经 AGENTS.md 与 MCP 服务器向 Claude Code、Codex、Cursor 等编码工具提供同一份记忆。支持 OpenAI/Anthropic/Google/Ollama 连接、本地模型免订阅运行、Agent 权限与操作审批。macOS/Windows/Linux 提供安装包，Android/iOS 在路线图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地记忆检索：100 万条记忆 36 ms（Apple M6），随回复约 20 ms 记忆开销
- 经 AGENTS.md 与 MCP 记忆服务器对接 Claude Code、Codex、Cursor、Copilot 等编码工具
- 可用既有订阅接入 Claude Code、Codex、Google Antigravity，无需单独 API key
- Girru Store 分发应用、技能、MCP 服务器与扩展

## 适用场景

- 组建多 Agent 团队按部门分工推进项目
- 让多个编码工具共享同一份项目记忆
- 在本地硬件上运行模型并保留数据自主控制
- 为部署工程师搭建连接业务系统的 Agent 工作区

## 场景标签

`多智能体` `AI 助手` `Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: Girru is an open-source workspace that brings your AI agents, projects, tools, and connected computers into one pla
> L151: Use supported local models alongside connected providers such as OpenAI, Anthropic, and Google. Available connecti
> L219: - 💻 **One memory for your coding tools.** One project brief reaches Claude Code, Codex, Antigravity, Cursor and Co

## 星数曲线

```mermaid
xychart-beta
    title "Dpro-at/Girru 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 1634
    line [71, 77, 78, 79, 92, 100, 107, 108, 110, 112, 113, 114, 115, 119, 120, 122, 124, 943, 1491, 1492, 1481, 1481]
```

2026-11-08 71 → 2026-12-08 1,481（+1,410）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8a17c85495c2` · [字段定义](../../DATASET.md)*
