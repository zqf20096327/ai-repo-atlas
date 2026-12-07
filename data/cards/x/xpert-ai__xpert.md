# xpert-ai/xpert

⭐ 467 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/xpert-ai/xpert) · [官网](https://xpertai.cn/en/) · 组织维护 · 中文 README

**构建与治理 AI Agent 团队的开源平台及桌面应用**

Xpert 是用于构建、运行和治理 AI Agent 团队的开源平台，提供运行时、权限、审批与审计；配套桌面应用 Xpert Bosi 汇集数字专家、插件与应用，可在云端计算机或本地 Shell 上执行指令（默认逐命令审批）。平台采用插件优先的 NestJS 架构，Agent 定义编译为 LangGraph 状态图，支持多 Agent 协作、工作流分支与检查点恢复。自托管需 2 CPU 核、4 GiB 内存与 Docker。社区版采用 AGPL-3.0，另有商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 定义编译为 LangGraph 状态图，支持分支、并行、迭代与子流
- 插件系统覆盖模型、工具/MCP、中间件、RAG、存储与视图等扩展点
- RAG 与 GraphRAG 证据检索并引用来源
- ChatKit/SDK 支持在 React、Vue、Angular、SAP UI5、Web Components 中嵌入

## 适用场景

- 搭建多 Agent 团队并通过工作流执行业务流程
- 在桌面端组合对话、文件与应用视图完成授权的本地操作
- 企业内通过语义模型与受治理工具查询和操作数据
- 将流式聊天与工具组件嵌入自有前端产品

## 场景标签

`Agent 框架` `多智能体` `RAG` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Xpert is the open-source platform for building and governing AI teams.
> L97: Xpert is a **plugin-first, modular NestJS platform**. A shared **Agent + Workflow runtime** powers AI teams, while 
> L101: - **AI Agents & workflows:** Agent definitions compile into LangGraph state graphs. The model–tool loop combines c

## 星数曲线

```mermaid
xychart-beta
    title "xpert-ai/xpert 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-21", "2026-12-04", "2026-12-07"]
    y-axis "stars" 465 --> 471
    line [466, 468, 469, 470, 469, 468, 467]
```

2026-11-07 466 → 2026-12-07 467（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `08f4ccf7130d` · [字段定义](../../DATASET.md)*
