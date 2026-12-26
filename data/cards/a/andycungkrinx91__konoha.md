# andycungkrinx91/konoha

⭐ 201 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/andycungkrinx91/konoha) · [官网](https://github.com/andycungkrinx91/konoha#readme) · 个人维护 · 中文 README

**给 AI 编码客户端的多智能体 MCP 编排服务器**

本地 MCP 服务器，向 AI 编码客户端提供 60 个有界工具（限定行数读取、SQLite FTS5 符号检索、技能索引），并以 LangGraph 状态机驱动 9 个专业 agent 走固定流水线：探索→规划→两道人工审批门→实现→QA→交付签收。要求 Node.js ≥24（node:sqlite FTS5），npm 全局安装或源码运行，支持 8 个 MCP 客户端接入。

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

- 60 个有界 MCP 工具：读取、grep、代码搜索均设输出上限
- 9 个专业 agent 的固定流水线，含两道三选项人工审批门
- SQLite FTS5 + Tree-sitter WASM AST + 混合向量代码索引
- Playwright 有头 E2E QA 与按工具统计的 token 节省记录

## 适用场景

- 让 AI 编码代理在大型仓库中做有界检索而非整仓读入
- 给代理编码流程加人工计划审批与交付签收关卡
- 跑带可视化浏览器窗口的前端 E2E 验证

## 场景标签

`编码 Agent` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L40: Konoha is a local MCP server that replaces that guessing with bounded tools. Instead of "read the repo", the client
> L56: **Prerequisites.** Node.js `>= 24.0.0` (`node:sqlite` with FTS5 is required; `bin/cli.ts` exits before loading modu

## 星数曲线

```mermaid
xychart-beta
    title "andycungkrinx91/konoha 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-21", "2026-12-26"]
    y-axis "stars" 178 --> 203
    line [180, 181, 201]
```

2026-12-19 180 → 2026-12-26 201（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `db5bd5426264` · [字段定义](../../DATASET.md)*
