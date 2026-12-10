# microsoft/simplechat

⭐ 161 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/microsoft/simplechat) · [官网](https://microsoft.github.io/simplechat/) · 组织维护

**在自管 Azure 上部署的安全 RAG 对话与工作流平台**

开源 Flask 应用，部署在用户自管的 Azure 环境中，提供基于检索的对话、可配置 AI 助手与可复用工作流。结合 Microsoft Entra ID 登录、Azure Cosmos DB 应用记录与 Azure AI Search 检索，支持文件上传引用、多步任务编排、定时工作流、内容安全审查与 RBAC。多数能力为管理员可选配置，可用性取决于角色、源权限与所配置服务。推荐通过 Azure Developer CLI 部署容器化 App Service，扩容前需配置共享 Redis 会话。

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

- 混合关键词/向量检索的工作区知识问答与引用溯源
- Entra ID 登录、RBAC 与工作区范围锁定的治理控制
- 多步任务编排、定时/触发工作流与运行历史检查
- 支持 Azure OpenAI、Foundry 及批准的自定义端点

## 适用场景

- 在自管 Azure 环境中搭建带权限控制的团队文档问答
- 复用提示词并配置聚焦的专属 AI 助手
- 将文档分析、比对与交付物生成固化为定时工作流

## 场景标签

`RAG` `文档问答` `聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: SimpleChat is an open-source Flask application for grounded conversations, focused AI assistants, and repeatable wor
> L15: |Grounded workspace knowledge|Ask questions using hybrid keyword/vector retrieval across permitted personal, group,
> L43: AI connections support compatible Azure OpenAI, Foundry, and approved custom endpoints. Azure Commercial and Govern

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/simplechat 星数(近 8 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-30", "2026-12-07", "2026-12-10"]
    y-axis "stars" 156 --> 162
    line [158, 159, 158, 157, 158, 159, 161, 161]
```

2026-11-11 158 → 2026-12-10 161（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c104845a483e` · [字段定义](../../DATASET.md)*
