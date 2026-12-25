# cacheplane/b4run

⭐ 246 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/cacheplane/b4run) · [官网](https://b4.run) · 组织维护

**给 TypeScript 开发者的 LangGraph.js 代理框架**

B4.run 是一个围绕 LangGraph.js 的 TypeScript 代理应用框架（自称 meta-framework）：提供文件系统路由、生成类型、工作区、沙箱执行、工具审批与权限控制、SQLite 本地持久化，默认构建输出可运行的 Node 服务器、Dockerfile 与 LangSmith 图产物。采用 fixture 回放使测试确定性执行，离线无需 API key。要求 Node.js 24+、npm 11，仅支持 TypeScript/Node.js，不支持 Python，当前处于 pre-1.0 阶段。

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
- tools.deny 与 tools.approve 工具策略，审批单次授权即失效
- fixture 回放的确定性测试路径，离线无需模型调用
- 默认构建输出 Node 服务器、Dockerfile 与 LangSmith 图产物

## 适用场景

- 给 TypeScript 团队搭建带文件路由与类型生成的 LangGraph.js 应用
- 对工具调用设人工审批门禁的代理流程
- 将已有 LangGraph.js 图以 graph 路由增量迁移

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An agent framework, the way I'd build it.
> L9: and approval around LangGraph.js. Keep your application code in TypeScript.
> L90: |**LangGraph.js**|The graph runtime, required by B4.run. B4.run adds application conventions around it rather than 
> L137:  conventions, or if your project requires Python. B4.run requires LangGraph.js

## 星数曲线

```mermaid
xychart-beta
    title "cacheplane/b4run 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-09", "2026-12-17", "2026-12-20", "2026-12-25"]
    y-axis "stars" 245 --> 250
    line [248, 249, 248, 247, 246, 246]
```

2026-11-26 248 → 2026-12-25 246（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `3a95b2d8a23a` · [字段定义](../../DATASET.md)*
