# gustavoeenriquez/MakerAi

⭐ 222 · Pascal · MIT · 推送 2026-12-20 · [GitHub](https://github.com/gustavoeenriquez/MakerAi) · [官网](https://www.youtube.com/@cimamaker3945) · 个人维护

**给 Delphi/FPC 开发者的原生 AI 应用框架：RAG、Agent、MCP**

面向 Delphi 与 Free Pascal 开发者的 AI 应用框架：提供 RAG 流水线（向量与图、VQL/GQL 查询语言）、带检查点与人工审批的自主 Agent 编排、MCP 服务器/客户端、SKILL.md 技能、A2A 协议、OpenTelemetry 追踪及 FMX 可视化聊天组件。通过专属驱动组件接入各 LLM 提供商，支持运行时切换提供商。要求 Delphi 10.4+（有限支持）、Delphi 12 起完整支持，另有 FPC 3.2+ 移植分支与 C++Builder 演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RAG 流水线带 SQL 风格查询语言 VQL/GQL，支持内存、SQLite、PostgreSQL 后端
- 自主 Agent 图编排，含检查点与 human-in-the-loop 审批
- MCP 服务器/客户端与 A2A 协议，暴露或调用远端 Agent
- 通用连接器可在运行时切换提供商而不改应用代码

## 适用场景

- 在 Delphi 桌面/企业应用中接入多家 LLM 提供商
- 用 Pascal 构建带审批流程的多 Agent 生产系统
- 为 Delphi 应用添加向量检索与知识图谱问答能力

## 场景标签

`RAG` `多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L21: But on top of that, MakerAI is a **complete AI application ecosystem** that lets you build production-grade intelli
> L24: - **Autonomous Agents** with graph orchestration, checkpoints, and human-in-the-loop approval
> L31: - **Universal Connector** — switch providers at runtime without changing your application code

## 星数曲线

```mermaid
xychart-beta
    title "gustavoeenriquez/MakerAi 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 217 --> 223
    line [218, 219, 220, 221, 222, 222]
```

2026-11-26 218 → 2026-12-25 222（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `55eb598d1433` · [字段定义](../../DATASET.md)*
