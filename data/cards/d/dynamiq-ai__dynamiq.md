# dynamiq-ai/dynamiq

⭐ 1,074 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/dynamiq-ai/dynamiq) · [官网](https://getdynamiq.ai) · 组织维护

**给开发者的 agentic AI 与 LLM 应用编排框架**

用于构建 RAG 与 LLM agent 应用的 Python 编排框架，要求 Python 3.11–3.14。核心机制：节点化 Workflow 组合 LLM 调用、agent、工具与内存，支持异步执行、多 agent 并行/串行编排、graph 编排器，以及 checkpoint 暂停恢复与 agent hooks（PII 脱敏、提示注入检查、工具策略）。内置 PDF/Word/PowerPoint/Excel 读取，按 extra 分发较大 SDK 的集成（向量库、SQL、沙箱等）；依赖 litellm 做多提供商接入，首次导入时按需加载。附带 dynamiq CLI 与官方平台交互。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RAG 与多 agent 的 Workflow 编排（并行/串行/graph 架构）
- agent hooks 与 checkpoints：guardrails、人工介入暂停恢复
- PDF/Word/PPT/Excel 读取内置，向量库/SQL/沙箱等按 extra 安装
- dynamiq CLI 可部署 workflow 为应用并管理知识库与评估

## 适用场景

- 构建检索增强生成（RAG）文档索引与问答流水线
- 编排多 agent 协作并接入代码沙箱执行复杂任务
- 给聊天机器人接入会话内存
- 需要 guardrails 与人工审批环节的 agent 流程

## 场景标签

`RAG` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Dynamiq is an orchestration framework for agentic AI and LLM applications
> L23: Dynamiq is your all-in-one Gen AI framework, designed to streamline the development of AI-powered applications. Dyn

## 星数曲线

```mermaid
xychart-beta
    title "dynamiq-ai/dynamiq 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-28", "2026-12-31"]
    y-axis "stars" 1071 --> 1075
    line [1072, 1073, 1074, 1074]
```

2026-12-02 1,072 → 2026-12-31 1,074（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `fd05b9ce2628` · [字段定义](../../DATASET.md)*
