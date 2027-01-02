# andycungkrinx91/konoha

⭐ 208 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/andycungkrinx91/konoha) · [官网](https://github.com/andycungkrinx91/konoha#readme) · 个人维护 · 中文 README

**为 AI 编码客户端提供本地 MCP 工具与多 agent 编排的平台**

Konoha 是一个本地运行的 MCP 服务器平台，与用户已有的 AI 编码客户端（Cursor、Claude Code、Codex、Antigravity 等 8 个）配合使用：提供 60 个只读 MCP 工具、9 个专项 agent，基于 LangGraph 状态机路由任务，用 SQLite FTS5 索引项目代码与技能指南，按需加载片段以减少上下文占用（README 称检索节省 60–90%，仅限有界检索）。附带密钥防护钩子、命令拦截与只读安全审查模式。通过 npm 全局安装，要求 Node.js >= 24。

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

- 60 个 MCP 工具与 9 个专项 agent，LangGraph 状态机路由
- SQLite FTS5 本地代码/技能索引，有界检索
- 8 个 AI 客户端的一键 MCP 配置与备份/恢复
- 始终开启的密钥读取拦截与破坏性命令防护钩子

## 适用场景

- 让 Cursor/Claude Code 等客户端可靠检索大型项目代码而非整文件阅读
- 统一维护项目规则指南，避免每个新会话重复粘贴
- 阻止 AI 客户端读取 .env、SSH 私钥等敏感文件
- 对基础设施做只读安全审查与后量子加密就绪评估

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L38: **Does Konoha replace my AI assistant?** No. Konoha is not an AI model and not a chat app. You keep using your exis
> L36: Konoha works alongside your AI coding assistant so it stays organized, finds project files reliably, and loads spec
> L14:  60 canonical MCP tools

## 星数曲线

```mermaid
xychart-beta
    title "andycungkrinx91/konoha 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 178 --> 210
    line [180, 181, 201, 203, 208, 208]
```

2026-12-19 180 → 2027-01-02 208（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `aece673f4ddc` · [字段定义](../../DATASET.md)*
