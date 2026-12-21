# Anton2025-11-06/DRAGON-AI

⭐ 201 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Anton2025-11-06/DRAGON-AI) · 个人维护 · 中文 README

**开源企业 Agent 平台：网关/RAG/工作流/智能体一体的 AI 中台**

自称完全开源的企业级 AI 平台，将模型网关、知识库 RAG、知识图谱、工作流编排、AgentScope ReAct 深度探索智能体与企业级 RBAC 收进同一工作区。后端为六个 FastAPI 微服务加 arq 四条异步流水线，前端 Vue3 + vben；每用户配 OpenSandbox 云沙箱与持久化工作区，智能体产物在对话内在线预览。模型接入 12 类能力 × 3 家供应商（OpenAI 兼容/通义千问/智谱）。部署依赖 MySQL、Redis、Nacos，支持 Docker compose 一键起全部服务；数据集/训练等模块 README 声明仅为空包骨架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容模型网关：12 类能力 × 3 家供应商，含申请审批与 API Key 流程
- 可视化工作流：21 类节点、人工审批、SSE/WS、多轮记忆、函数调用
- 知识库混合检索：BM25 + dense kNN 动态加权，图谱增强与 RAGAS 评测
- AgentScope ReAct 智能体 + 每用户云沙箱持久化工作区与产物自动渲染

## 适用场景

- 在企业内自建统一接入多供应商模型的网关与权限体系
- 搭建带人工审批节点的工作流来自动化复杂业务任务
- 构建文档/图/音视频三类知识库并做混合检索与评测
- 让智能体在沙箱中执行任务并交付可在线预览的产物

## 场景标签

`模型网关` `工作流自动化` `RAG` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L12: > 把 **模型网关、知识库 RAG、知识图谱、工作流编排、深度探索智能体（Harness）与企业级 RBAC** 收进同一个工作区，数据、模型与权限都由你自己掌握。
> L24: |深度探索（Harness）|让智能体真正执行任务并交付成果|AgentScope ReAct + 每用户云沙箱、持久化工作区、在线预览与产物交付|
> L152: **✅ 已开发（可直接使用）**：`service_system`（RBAC / ACL / 模型广场 / 监控）、`service_login`、`service_gateway`（含 AI 模型网关）、`service_wo

## 星数曲线

```mermaid
xychart-beta
    title "Anton2025-11-06/DRAGON-AI 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-07", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 200 --> 214
    line [212, 213, 204, 201, 201]
```

2026-11-22 212 → 2026-12-21 201（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `78653578be3f` · [字段定义](../../DATASET.md)*
