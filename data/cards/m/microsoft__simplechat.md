# microsoft/simplechat

⭐ 167 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/microsoft/simplechat) · [官网](https://microsoft.github.io/simplechat/) · 组织维护

**部署在自有 Azure 上的文档 RAG 对话与工作流应用**

开源 Flask 应用，运行在用户自管的 Azure 部署上，提供基于混合检索的文档对话、个人与群组工作区、带引用的文件问答、可复用的保存提示与 agent 配置、多步任务编排（Orchestrate）、定时工作流、表格分析与文件同步导入。依赖 Microsoft Entra ID 登录、Cosmos DB、Azure AI Search 与可配置的 AI 连接，采用 RBAC 与内容安全等治理控制，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Azure AI Search 的混合关键词/向量检索，回答附带引用证据
- 多步任务编排：生成计划供审阅/编辑/批准后逐步执行
- 保存的提示、agent 与动作可复用，含角色与作用域控制
- 支持内容安全筛查、反馈收集与对话归档治理功能

## 适用场景

- 在自管 Azure 环境中搭建面向员工的文档问答系统
- 按工作区/角色隔离地共享知识与协作对话
- 将重复性分析任务保存为定时工作流自动运行
- 对多份文档进行对比分析与生成报告交付物

## 场景标签

`工作流自动化` `聊天机器人` `文档问答` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L5: SimpleChat is an open-source Flask application for grounded conversations, focused AI assistants, and repeatable wor
> L36: |Grounded workspace knowledge|Ask questions using hybrid keyword/vector retrieval across permitted personal, group,

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/simplechat 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-16", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 158 --> 168
    line [159, 161, 162, 163, 164, 165, 166, 167, 167]
```

2026-12-03 159 → 2027-01-02 167（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `89322c0d1a10` · [字段定义](../../DATASET.md)*
