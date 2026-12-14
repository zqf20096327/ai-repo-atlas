# EpicStaff/EpicStaff

⭐ 512 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/EpicStaff/EpicStaff) · [官网](https://www.epicstaff.com/) · 组织维护

**自托管可视化 AI agent 流程编排平台，供运营团队拥有流程**

基于 Django 后端的节点式可视化 AI agent 编排平台，部署模式为自托管、source-available。工程师通过 MCP 与 Python 接入内部系统，运营团队在可视化画布上查看、编辑、审计 agent 流程；内置状态持久化、会话账本、沙箱执行、按 agent 权限控制。RAG 依赖内置向量库，记忆存储于 PostgreSQL（pgvector）与 Redis。安装需 Git 与 Docker Desktop，脚本一键部署；许可证为 PolyForm Perimeter License 1.0.0。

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

- 节点式可视化编辑器，流程对运营团队可读可改
- LLM 与 Embedder 可切换 OpenAI、Anthropic 或本地自定义模型
- RAG 支持文档上传与 Naive Vector Search / GraphRAG 索引策略
- 双层 agent 记忆（短期窗口 + 长期状态），存于 PostgreSQL/pgvector 与 Redis

## 适用场景

- 运营团队自建并审计多 agent 自动化流程
- 工程师通过 MCP/Python 把内部系统接入 agent 编排
- 上传文档构建知识库供 agent 检索
- 通过 webhook 从外部系统触发流程执行

## 场景标签

`多智能体` `工作流自动化` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18:  EpicStaff is a platform for building AI agent flows that operations teams own.
> L20: The deployment model is self-hosted and source-available. Engineers connect EpicStaff to your internal systems thro
> L87: |LLM & Embedder Providers|Native support for switching between major providers like OpenAI and Anthropic, or integr

## 星数曲线

```mermaid
xychart-beta
    title "EpicStaff/EpicStaff 星数(近 11 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-14"]
    y-axis "stars" 510 --> 518
    line [517, 515, 516, 515, 513, 511, 513, 514, 513, 512, 512]
```

2026-11-15 517 → 2026-12-14 512（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `f7b81c9cc541` · [字段定义](../../DATASET.md)*
