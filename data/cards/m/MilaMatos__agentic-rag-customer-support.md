# MilaMatos/agentic-rag-customer-support

⭐ 3 · Python · 推送 2026-12-09 · [GitHub](https://github.com/MilaMatos/agentic-rag-customer-support) · 个人维护

**面向 B2B ERP 客服的多智能体 RAG Copilot**

为 B2B SaaS ERP 技术支持构建的多智能体 RAG 系统：使用 PostgreSQL/pgvector 做向量检索，接入 NVIDIA NIM API 生成回答，支持 N1 一线到 N2/N3 专家的人工介入（Human-in-the-Loop）工单流转。后端为 FastAPI + WebSocket 实时通信，前端 React + Vite + Tailwind 提供客户、N1 客服、N2/N3 专家三种视图。通过 Docker Compose 一键部署，附带 pytest 测试套件与 LLM 评测基准分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pgvector 向量检索 + 多智能体 RAG 流水线，含手册摄取脚本
- N1 → N2/N3 的人工介入流转与三种角色视图（客户/客服/专家）
- FastAPI + WebSockets 实时接口，提供 Swagger 文档与健康检查
- 24 项无 LLM 调用的快速测试，另含带真实 LLM 调用的测试集

## 适用场景

- 为 B2B SaaS 产品搭建 N1 技术支持自动应答
- 在客服流程中保留人工升级与专家介入环节
- 基于产品手册构建向量检索问答

## 场景标签

`RAG` `多智能体` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L3: Copiloto de suporte B2B multi-agente com RAG (`pgvector`), fluxo Human-in-the-Loop (N1 → N2/N3), API FastAPI com Web
> L8: - Chave de API válida da NVIDIA NIM (`NVIDIA_API_KEY`)

## 星数曲线

```mermaid
xychart-beta
    title "MilaMatos/agentic-rag-customer-support 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0aa7c416b826` · [字段定义](../../DATASET.md)*
