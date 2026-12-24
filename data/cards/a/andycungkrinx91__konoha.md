# andycungkrinx91/konoha

⭐ 181 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/andycungkrinx91/konoha) · [官网](https://github.com/andycungkrinx91/konoha#readme) · 个人维护 · 中文 README

**为 AI 编程客户端提供多智能体 MCP 编排服务器**

本地运行的 MCP 服务器，向 Claude Code、Cursor 等 8 种编程客户端提供 60 个 MCP 工具：限界文件读取（150/250 行上限）、SQLite FTS5 符号索引与 Tree-sitter AST 检索、技能加载（单技能 ≤8,000 字节）。工作流由 LangGraph 状态机驱动 9 个专业 agent，经两次人工审批门（计划批准、交付签核）后执行实现、Playwright E2E 与文档产出。需 Node.js ≥24，npm 全局安装或源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 个 MCP 工具与 9 个专业 agent 的固定流水线编排
- SQLite FTS5 + Tree-sitter WASM + Granite/MiniLM 混合向量的代码检索
- 两次 HITL 审批门，HITL 模式下不自动推进
- 本地 headed Playwright/Chromium E2E 测试与报告

## 适用场景

- 让 AI 编程客户端以限界工具读取大型仓库而非整文件塞入上下文
- 提交 UI 缺陷后由多 agent 流水线完成修复并附测试证据
- 统计每个工具调用的实际 token 节省

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L40: Konoha is a local MCP server that replaces that guessing with bounded tools. Instead of "read the repo", the client
> L113: |1|`@sannin`|Registers the task, checks it is answerable, picks the specialists|
> L14:  60 canonical MCP tools

## 星数曲线

```mermaid
xychart-beta
    title "andycungkrinx91/konoha 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 179 --> 182
    line [180, 181, 181]
```

2026-12-19 180 → 2026-12-24 181（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `de8cb0290638` · [字段定义](../../DATASET.md)*
