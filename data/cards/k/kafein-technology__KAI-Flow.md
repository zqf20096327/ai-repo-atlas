# kafein-technology/KAI-Flow

⭐ 59 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/kafein-technology/KAI-Flow) · [官网](https://kaiflow.io) · 组织维护

**可视化节点式平台：构建与运行 LLM/Agent/RAG 工作流**

基于拖拽画布的 AI 工作流编排平台，节点类型覆盖 LLM、Agent、工具（网页搜索、代码执行）、Memory、Embeddings、向量库、文档加载器、文本切分与触发器。后端为 FastAPI + LangChain/LangGraph，向量检索用 PostgreSQL + pgvector，调度用 APScheduler，认证支持 JWT 与 Keycloak。提供 Docker Compose 一键启动与本地 venv/Conda 开发路径，Agent 可导出为 npm 上的可嵌入聊天 Widget。本地开发需 Python 3.13 与 Node.js 22，依赖 PostgreSQL 服务。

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

- 拖拽式可视化工作流画布（XYFlow）覆盖 LLM/Agent/RAG/自动化管线
- 支持本地、NFS、SMB、PVC 存储的零拷贝模型扫描（模型安全部署契约）
- Agent 可导出为 npm 包 @kaiflow/widget 嵌入其他网站
- 内置 cron 定时调度与 Keycloak/JWT 认证集成

## 适用场景

- 搭建问答、文档处理与网页搜索结合的 AI 助手工作流
- 将构建好的 Agent 以聊天 Widget 嵌入自有站点
- 定时触发数据集成与自动化任务管线

## 场景标签

`工作流自动化` `Agent 框架` `RAG` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L22:  KAI Flow: a visual platform for building AI-powered assistants
> L172: * **Visual Workflow Builder**: Drag-and-drop interface powered by XYFlow 13 for creating AI agents and chains.
> L176: * **Node Types**: LLMs, Agents, Tools (Web Search, Code Execution), Memory, Embeddings, Vector Stores, Document Lo

## 星数曲线

```mermaid
xychart-beta
    title "kafein-technology/KAI-Flow 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-03", "2026-12-07", "2026-12-22"]
    y-axis "stars" 57 --> 61
    line [58, 59, 60, 59, 59]
```

2026-11-23 58 → 2026-12-22 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1b42d80acdcf` · [字段定义](../../DATASET.md)*
