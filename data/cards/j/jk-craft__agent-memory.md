# jk-craft/agent-memory

⭐ 7 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/jk-craft/agent-memory) · 个人维护 · 中文 README

**给编程 Agent 提供治理型长期记忆的 MCP 服务器与 CLI**

基于内嵌 SQLite WAL 的四层认知记忆引擎（工作核心块、情景记忆、双时态知识图谱、程序性规则与 AST 漂移守护），为零 Docker、零外部数据库、零运行时依赖的本地优先架构。通过双传输 MCP 服务器（stdio 与 Streamable HTTP）向 Claude Code、Codex、Cursor 等 MCP 客户端提供 22 个工具与 4 个资源，同时提供 CLI、本地 React Web 审核台与 GitHub Actions PR 守护。记忆需经人工审核队列发布，证据锚定到源码 file:line 并做漂移检测。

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

- 双传输 MCP Server：stdio 与 Streamable HTTP，22 个工具与 4 个资源
- 四层记忆架构：核心块、Ebbinghaus 情景衰减、双时态三元组、AST 漂移守护
- 本地 Web 审核台支持 Accept/Revise/Defer/Reject 人工把关
- 证据漂移检测（verified/shifted/out_of_range/missing）与双语召回基准

## 适用场景

- 让编程 Agent 跨会话记住项目规则与踩坑经验
- 团队共享经人工审核的项目记忆并接入 GitHub PR 检查
- 代码演进后检测旧规则证据是否漂移
- 通过飞书/企业微信/钉钉等接收记忆审核通知

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Agent Memory v4.0** is a local-first, **four-tier cognitive memory engine** built on a single embedded **SQLite W
> L22: - **Dual-Transport MCP Server (`agent-memory-mcp`)** — **22 tools & 4 resources** over both local `stdio` and **202

## 星数曲线

```mermaid
xychart-beta
    title "jk-craft/agent-memory 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-30 7 → 2027-01-02 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `326b5189c182` · [字段定义](../../DATASET.md)*
