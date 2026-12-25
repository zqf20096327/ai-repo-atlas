# Aiden-ML/EVALS-Studio

⭐ 23 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Aiden-ML/EVALS-Studio) · 个人维护 · 中文 README

**本地优先的后端与 AI Agent/RAG 评测编排与人机协同工作台**

面向包含传统后端/API 与 AI Agent/RAG 模块的混合型软件，提供自动化评测与人机协同编排：将静态安全扫描、CVE 审计、OpenAPI 契约测试、集成并发测试、需求验收及 RAG/Agent 质量评测统一为 18 项可插拔原子能力。支持 Agent 对话轨与无限画布自主编排双轨操作，异步分层流水线在阶段间透传缺陷上下文，断点持久化至 SQLite 支持续跑与孤儿恢复。本地优先架构零云端强制依赖，提供基于外部公开数据集的可复现实测基准报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 项可插拔原子能力覆盖代码安全、接口契约、集成并发、回归验收与 AI 评测
- Agent 对话轨与无限画布自主编排双轨工作体验，含人工审批门禁与 Steering Queue
- 异步分层编排：同层真并发、跨层透传上下文，SQLite 断点续跑与孤儿恢复
- 基于 OWASP、HaluEval、BFCL、InjecAgent 等外部基准的可复现实测报告

## 适用场景

- 为后端 API 与 AI Agent/RAG 应用建立研发与发布门禁评测
- 编排带人工审批环节的多阶段自动化评测流水线
- 离线环境下运行 RAG 检索召回与 Agent 工具准确率评测

## 场景标签

`模型评测` `RAG` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: **EVALS-Studio** 是一款面向现代混合型软件（传统后端 / API / 数据库业务 + AI Agent / RAG 模块）的**本地优先自动化评测编排与人机协同工作台**。
> L67: |**AI 能力与安全评测**|4|RAG 检索召回与精度 (`cap-rag-ret`) · RAG 防幻觉与拒答 (`cap-rag-faith`) · Agent 工具准确率 (`cap-agent-tool`) · Age

## 星数曲线

```mermaid
xychart-beta
    title "Aiden-ML/EVALS-Studio 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1 --> 25
    line [3, 5, 9, 13, 14, 18, 21, 23]
```

2026-12-18 3 → 2026-12-25 23（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d21d20d80967` · [字段定义](../../DATASET.md)*
