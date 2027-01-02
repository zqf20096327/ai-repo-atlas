# cacheplane/b4run

⭐ 246 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/cacheplane/b4run) · [官网](https://b4.run) · 组织维护

**面向 TypeScript 团队的 LangGraph.js 生产级 Agent 框架**

基于 LangGraph.js 的 TypeScript 框架，为 agent 开发添加文件系统路由、生成的类型、工作区、沙箱执行与审批机制。开发者在一个路由 index.ts 中写 agent 入口，工具放 src/tools/，框架在 typegen 与构建时生成路由/状态/工具声明；默认构建产出可运行的 Node 服务器、Dockerfile 与 LangSmith 图工件。测试默认用 fixture 离线回放，不调用模型。需 Node.js 24+ 与 npm 11；API 为 pre-1.0，仍在变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 文件系统路由承载 agent/workflow/graph/chain 入口
- fixture 回放的确定性离线测试，失败于未匹配交互
- tools.deny 与 tools.approve 工具策略，审批走一次性授权
- 默认构建产出 Node 服务器、Dockerfile 与 LangSmith 工件

## 适用场景

- 用 TypeScript + LangGraph.js 搭建带文件路由规范的 agent 项目
- 在关键工具调用（如提交工单）处加入人工审批门槛
- 以 fixture 测试保证 agent 开发循环离线可复现
- 将已有 LangGraph.js 图以 graph 路由增量迁移

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: B4.run adds file-system routes, generated types, workspaces, sandbox execution,
> L96: |**LangGraph.js**|The graph runtime, required by B4.run. B4.run adds application conventions around it rather than 
> L139: - **A good fit:** a TypeScript team wants LangGraph.js with file-system routes,

## 星数曲线

```mermaid
xychart-beta
    title "cacheplane/b4run 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-17", "2026-12-20", "2027-01-02"]
    y-axis "stars" 245 --> 250
    line [249, 248, 247, 246, 246]
```

2026-12-04 249 → 2027-01-02 246（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `bb686db7a378` · [字段定义](../../DATASET.md)*
