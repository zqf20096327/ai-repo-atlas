# HPD-AI/HPD-AI-Framework

⭐ 18 · C# · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/HPD-AI/HPD-AI-Framework) · [官网](https://hpd-ai.github.io/HPD-AI-Framework/) · 组织维护

**供开发者用 C#/.NET 构建生产级 AI 应用的框架包家族**

一组 C# (.NET) 框架包，覆盖 AI agent 构建、RAG、图工作流、ML 管线、文档提取、认证、API 网关、实时媒体、沙箱执行与金融账本等场景，各包独立发布、按需选用。HPD-Agent 支持与模型对话、调用工具、事件流、会话管理、子 agent 分派，可选集成 MCP 服务器与 OpenAPI 描述的 REST API，并可将托管 agent API 发布为 OpenAPI 3.1。HPD-Agent 当前为 0.9.7 版，1.0 才提供 API 与持久化兼容承诺。README 未提供安装命令，各包源码与文档位于各自仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- HPD-Agent：模型对话、工具调用、事件流、子 agent 分派与会话管理
- 可选集成 MCP 服务器与 OpenAPI REST API，agent API 可发布为 OpenAPI 3.1
- HPD-RAG 各环节（摄入/存储/检索/重排/评估）可独立替换或移除
- HPD-Graph 支持路由、并行层、检查点续跑与人工/外部等待

## 适用场景

- 在 .NET 应用中构建生产级 AI agent
- 搭建可独立替换组件的 RAG 检索系统
- 运行带检查点与人工等待节点的类型化工作流图
- 在不引入独立服务的情况下为 ASP.NET 应用加入认证能力

## 场景标签

`工作流自动化` `RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A set of C# (.NET) frameworks for building production AI applications, autonomous agents, sandboxed compute environm
> L11: Use HPD-Agent to build production agents that can talk to models, call native and external tools, stream events, ma

## 星数曲线

```mermaid
xychart-beta
    title "HPD-AI/HPD-AI-Framework 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-01 18 → 2026-12-30 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1dd58216e57a` · [字段定义](../../DATASET.md)*
