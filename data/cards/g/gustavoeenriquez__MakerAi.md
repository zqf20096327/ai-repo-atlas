# gustavoeenriquez/MakerAi

⭐ 220 · Pascal · MIT · 推送 2026-12-16 · [GitHub](https://github.com/gustavoeenriquez/MakerAi) · [官网](https://www.youtube.com/@cimamaker3945) · 个人维护

**面向 Delphi 开发者的原生 AI 应用框架：RAG、Agent、MCP 接入**

MakerAI Suite 是一个以 Delphi（及 Free Pascal/Lazarus、C++Builder）原生组件形式提供的 AI 应用框架：提供各厂商专属 API 组件与运行时通用连接器，内置向量/图 RAG（VQL/GQL 查询语言）、图编排的自主 Agent（含检查点与人工审批）、MCP 服务端与客户端、A2A 协议、SKILL.md 技能加载、OpenTelemetry 追踪与 FMX 多模态聊天 UI。支持 Delphi 10.4+（部分支持），Delphi 12 起完整支持；FPC 需 3.2+ 且在 fpc 分支。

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

- 向量与图 RAG，配套 SQL 风格查询语言 VQL/GQL
- 图编排的自主 Agent，支持检查点与人工审批（human-in-the-loop）
- MCP 服务端/客户端与 A2A Agent 间协议
- 运行时通用连接器，切换 Provider 不改应用代码

## 适用场景

- 在 Delphi/FPC 应用中集成多厂商 LLM 能力
- 构建带检索增强的多 Agent 生产系统
- 给模型暴露本地工具（PDF/视觉/语音/Shell 等）与知识图谱查询

## 场景标签

`RAG` `Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: Yes, MakerAI includes **native, provider-specific components** that give you direct, full-fidelity access to each p
> L21: But on top of that, MakerAI is a **complete AI application ecosystem** that lets you build production-grade intelli
> L24: - **Autonomous Agents** with graph orchestration, checkpoints, and human-in-the-loop approval

## 星数曲线

```mermaid
xychart-beta
    title "gustavoeenriquez/MakerAi 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-27", "2026-11-28", "2026-12-17"]
    y-axis "stars" 217 --> 221
    line [218, 219, 220, 220]
```

2026-11-18 218 → 2026-12-17 220（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `42712d842bbc` · [字段定义](../../DATASET.md)*
