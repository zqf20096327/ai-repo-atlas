# cacheplane/b4run

⭐ 246 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/cacheplane/b4run) · [官网](https://b4.run) · 组织维护

**TypeScript agent 框架：基于 LangGraph.js 组织生产级 agent**

B4.run 是围绕 LangGraph.js 的 TypeScript 元框架，将 agent/workflow 组织为文件系统路由，自动发现入口并生成路由、参数、状态与工具的 TypeScript 类型声明。提供 fixture 回放的确定性测试循环、SQLite 默认持久化、工具策略（tools.deny/tools.approve 人工审批）、权限与可选沙箱隔离。默认构建输出可运行的 Node 服务器、Dockerfile 与 LangSmith 图工件；要求 Node.js 24+ 与 npm 11，处于 pre-1.0 阶段，API 仍在变动。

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

- 文件系统路由 + typegen 生成 TypeScript 类型声明
- fixture 回放的确定性测试，live/recording 需显式开启
- tools.approve 单次使用审批授权与可选沙箱隔离
- 默认构建产出 Node 服务器、Dockerfile 与 LangSmith 工件

## 适用场景

- 用 TypeScript 和 LangGraph.js 搭建带审批门的 agent 应用
- 从既有 LangGraph.js 图增量迁移到文件系统路由结构
- 需要确定性离线测试的 agent 工程化开发流程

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `3f792b388f56` · [字段定义](../../DATASET.md)*
