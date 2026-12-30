# EpicStaff/EpicStaff

⭐ 513 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/EpicStaff/EpicStaff) · [官网](https://www.epicstaff.com/) · 组织维护

**给运营团队自托管的 AI Agent 流程编排平台**

基于 Django 后端的节点式可视化 Agent 编排平台，自托管、源码可用。工程师通过 MCP 与 Python 接入内部系统，运营团队在可视化编辑器中查看、编辑、审批流程；提供会话记录、沙箱执行、按 Agent 的权限控制等治理机制。功能涵盖 RAG（内置向量库、Naive Vector Search/GraphRAG）、自定义 Python 工具、节点内代码执行、Webhook 触发、人工审批节点、双层持久记忆（PostgreSQL+pgvector 与 Redis）、语音交互与图像生成。许可为 PolyForm Perimeter License 1.0.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节点式可视化编辑器运行在 Django 后端之上，节点可含自定义 Python 代码
- 内置 RAG：文档上传、知识集合、Naive Vector Search 与 GraphRAG 索引策略
- 人工审批节点：暂停会话等待布尔/选项/文本答案后恢复
- 双层 Agent 记忆：短期窗口上下文加 PostgreSQL(pgvector)/Redis 长期状态

## 适用场景

- 运营团队自行搭建、修改和审计多 Agent 自动化流程
- 工程师用 Python/MCP 把内部系统接入 Agent 流程
- 在流程关键节点插入人工审批并留痕
- 上传文档构建知识库供 Agent 检索增强

## 场景标签

`Agent 记忆` `多智能体` `工作流自动化` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L18:  EpicStaff is a platform for building AI agent flows that operations teams own.
> L82: EpicStaff is built for engineers shipping multi-agent systems to production. A node-based visual editor sits over a
> L87: |LLM & Embedder Providers|Native support for switching between major providers like OpenAI and Anthropic, or integr

## 星数曲线

```mermaid
xychart-beta
    title "EpicStaff/EpicStaff 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-27", "2026-12-30"]
    y-axis "stars" 511 --> 515
    line [513, 514, 513, 512, 513, 513]
```

2026-12-01 513 → 2026-12-30 513（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f4a81cd8ed6a` · [字段定义](../../DATASET.md)*
