# andycungkrinx91/konoha

⭐ 180 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/andycungkrinx91/konoha) · [官网](https://github.com/andycungkrinx91/konoha#readme) · 个人维护 · 中文 README

**面向 AI 编码客户端的本地 MCP 编排服务器：提供受限工具与多 agent 流水线**

Konoha 是一个本地 MCP 服务器，为 AI 编码客户端提供 60 个受限工具（范围读取、SQLite 符号索引搜索、技能加载、Playwright QA 等），以减少上下文消耗。内部由 LangGraph 状态机驱动 9 个专职 agent（路由、探索、规划、实现、评审等），流水线含两次人工审批门与最多 7 轮的有界修复循环。通过 npm 全局安装或源码运行，要求 Node.js >= 24（需 node:sqlite FTS5），支持 8 种 MCP 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 个 MCP 工具替代整库读取，读行/搜索/技能输出均有上限
- 9 个专职 agent 组成固定流水线，两次人工审批门（HITL 模式不自动推进）
- SQLite FTS5 + Tree-sitter WASM AST + Granite/MiniLM 混合向量的代码检索
- 技能导入规范化与 Guardian 风险扫描、Akatsuki 蓝队门控

## 适用场景

- 让 AI 编码客户端通过 MCP 工具以小步读取方式探索大型仓库
- 以固定流水线和审批门执行带测试证明的前端/后端修改任务
- 通过 konoha savings 查看每次任务的实际 token 节省
- 通过 Telegram 远程机器人提交并排队编码任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L40: Konoha is a local MCP server that replaces that guessing with bounded tools. Instead of "read the repo", the client
> L56: **Prerequisites.** Node.js `>= 24.0.0` (`node:sqlite` with FTS5 is required; `bin/cli.ts` exits before loading modu
> L100: Konoha is not a chat wrapper: it runs one fixed pipeline and stops twice to ask you. Here is the shape of a real e


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `046b7efb61e1` · [字段定义](../../DATASET.md)*
