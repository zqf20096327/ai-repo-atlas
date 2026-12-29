# clouisle/Clouisle

⭐ 17 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/clouisle/Clouisle) · [官网](https://clouisle.asia) · 组织维护 · 中文 README

**自托管的团队 Agent 协作平台：可视化编排+共享知识库**

面向团队协作的开源 Agent 平台，三大支柱：可视化 Workflow 编排（19 种节点、子工作流嵌套）配生产级 Agent Harness（Bubblewrap 沙箱执行、SKILL.md 技能包、MCP 工具、人机协同审批）；将文档与飞书/微信内容转为共享知识库与实体关系记忆图谱，采用 hybrid RAG、重排序与检索评测实验室；每位成员有基于自身上下文的 Personal Agent。企业能力含多租户、RBAC、SSO、TOTP 2FA、审计日志与 23 个 LLM provider 注册码。通过 Docker Compose/Helm 自托管部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 种节点的拖拽式可视化 Workflow 编排，支持子工作流与 agent 节点
- hybrid RAG：Qdrant 向量 + BM25 词法检索 + RRF 融合，附检索 A/B 评测实验室
- 23 个 LLM provider 统一配置，支持 chat/embedding/图像/视频/TTS/STT 等能力注册
- Bubblewrap 沙箱代码执行、SKILL.md 技能包与 MCP 协议工具集成

## 适用场景

- 为企业搭建自托管的团队知识库问答与 Agent 工作流
- 把飞书/微信群聊中的分散知识沉淀为共享记忆图谱
- 以拖拽方式编排多 Agent 流水线并接入人工审批
- 按团队配额与 RBAC 管控各成员可用的模型与工具

## 场景标签

`多智能体` `工作流自动化` `文档问答` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L28: - **Visual Workflow Orchestration + Production Agent Harness**: Move beyond chat-only demos by pairing an intuitive
> L74: Every provider is configured from the admin console: you supply the API key, optional base URL, model ID, and capab
> L128: - Docker and Docker Compose v2 for single-server deployment

## 星数曲线

```mermaid
xychart-beta
    title "clouisle/Clouisle 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-29"]
    y-axis "stars" 16 --> 20
    line [19, 18, 17, 17]
```

2026-11-30 19 → 2026-12-29 17（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5a7e53c81d19` · [字段定义](../../DATASET.md)*
