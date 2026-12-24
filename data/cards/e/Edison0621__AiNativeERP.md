# Edison0621/AiNativeERP

⭐ 12 · C# · MIT · 推送 2026-07-13 · [GitHub](https://github.com/Edison0621/AiNativeERP) · 个人维护 · 中文 README

**自然语言驱动企业运营的开源 AI-Native ERP 参考实现**

一套可完整运行的 AI-Native ERP 参考实现（MIT 许可），把自然语言设计为企业系统入口：用户提问经先 Domain 后 Intent 的意图识别，由 Coordinator 与 7 个领域 Agent 编排 28+ 受控 Tool 调用业务服务，写操作走草稿确认流程，全程留 Agent Trace 与审计日志；知识库用 Qdrant + Ollama 嵌入约 2100 条制度/流程示例，与意图训练样本分池。后端 .NET 10，前端 React 18 + Ant Design，提供 Demo 种子数据与多角色账号，面向技术评估、Agent+ERP 落地学习与二次开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 7 个领域 Agent + Coordinator 双层编排，28+ 受控业务 Tool 带风险等级与审批约束
- 28 个 Intent Schema，先 Domain 后 Intent，歧义时澄清；HR/制度等边界样本有负样本单测
- Qdrant + Ollama（nomic-embed-text）RAG 知识库，制度正文与意图训练样本分池
- Guardrails 安全护栏、Human-in-the-Loop 写操作确认、Agent Trace 可回放

## 适用场景

- 评估 AI + ERP 落地时参考 Intent/Tool/Service 分层治理架构
- 学习 Agent 编排、Tool Calling 与 RAG 如何和业务服务解耦
- 用 Demo 数据向业务方演示自然语言驱动 ERP 的体验
- fork 后扩展新 Tool 与 Intent 做二次开发

## 场景标签

`RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: **AI Native ERP** 是一套开源的、可完整运行的 **AI-Native 企业资源规划（ERP）参考实现**（MIT License）。
> L30: 用户说人话 → 识别业务域与意图 → Agent 编排受控 Tool → Application Service 执行业务
> L65: |AI / Agent|DeepSeek、Microsoft Semantic Kernel / Agent Framework|

## 星数曲线

```mermaid
xychart-beta
    title "Edison0621/AiNativeERP 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-12 10 → 2026-12-24 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `472b2a9bd455` · [字段定义](../../DATASET.md)*
