# langchain-ai/deployment-cookbook

⭐ 23 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/langchain-ai/deployment-cookbook) · [官网](https://docs.langchain.com/langsmith/deployment) · 组织维护

**在生产环境部署 LangChain agent 的参考实现与示例集**

langchain-ai 维护的部署示例仓库，提供一个在生产环境运行 LangChain agent 的全栈参考实现：带流式 UI 的聊天应用、子 agent 委派与线程历史。当前示例 js-langsmith 将 deep agent 运行在 LangSmith Agent Server 上，Vite + React 前端通过 @langchain/react 2.0 从服务器流式读取，可部署到 Vercel、Netlify 或 Cloudflare Pages；示例内 search_web 与 calculator 工具均为 mock，无需外部服务即可运行，并附从本地到部署的完整教程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生产环境运行 LangChain agent 的全栈参考实现（流式 UI + 子 agent + 线程历史）
- js-langsmith 示例运行在 LangSmith Agent Server，前端部署到 Vercel/Netlify/Cloudflare Pages
- 内置 mock 工具，示例无需外部服务即可运行

## 适用场景

- 为 LangChain agent 搭建可流式输出的生产级聊天前端
- 参考 coordinator/researcher 结构组织子 agent 委派
- 查看部署 agent 与 UI 的完整流程教程

## 场景标签

`Agent 框架` `教程课程` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L3: A reference implementation for running a LangChain agent in production: a full-stack chat app with a streaming UI, s
> L7: `js-langsmith` runs a deep agent on LangSmith Agent Server. Its Vite + React chat UI streams from the server with `@

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/deployment-cookbook 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-28", "2026-12-05", "2026-12-22"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-23 20 → 2026-12-22 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a2923c2434d0` · [字段定义](../../DATASET.md)*
