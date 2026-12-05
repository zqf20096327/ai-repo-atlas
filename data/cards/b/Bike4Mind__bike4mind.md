# Bike4Mind/bike4mind

⭐ 97 · TypeScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/Bike4Mind/bike4mind) · [官网](https://bike4mind.com/) · 组织维护

**自托管 AI 工作台：笔记本+智能体+RAG 多模型工作区**

开源核心（open-core）的 AI 知识平台，将笔记本、ReAct 自主智能体、RAG 知识引擎（分块、向量检索、集合与标签）、语音图像与多步任务规划（Quest Master）整合在同一工作区，支持在 Anthropic、OpenAI、Gemini、xAI 及本地 Ollama 间切换模型。提供托管服务、桌面客户端与 Docker 自托管三条使用路径；仓库以 pnpm + Turborepo 单体仓库组织，核心引擎以 @bike4mind/* 包发布。商业闭源部分限定为多租户托管服务与增值组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型接入：Anthropic/OpenAI/Gemini/xAI/本地 Ollama 及图像模型
- Quest Master 多步并行任务规划，含视觉审查、联网搜索与人工介入步骤
- RAG 知识引擎：智能分块、向量搜索、集合与标签
- 自托管 Docker 部署与桌面客户端（可接 OpenAI 兼容推理服务器）

## 适用场景

- 在同一工作区跨多家模型服务商进行对话与知识管理
- 对自有文档建立 RAG 知识库并让智能体检索作答
- 在自己的服务器上自托管 AI 工作台并保留数据

## 场景标签

`知识库管理` `RAG` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: An open-core AI knowledge platform — a multi-model workspace where notebooks, autonomous agents, and a RAG knowledge
> L14: Bike4Mind is an AI-powered knowledge platform that wires a superset of AI technologies together behind one workspac
> L19: - **AI Agents** — autonomous ReAct-style agents that carry out complex tasks against your tools and knowledge.

## 星数曲线

```mermaid
xychart-beta
    title "Bike4Mind/bike4mind 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-12-05"]
    y-axis "stars" 89 --> 98
    line [94, 90, 95, 96, 97, 97]
```

2026-11-02 94 → 2026-12-05 97（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `11f390f631da` · [字段定义](../../DATASET.md)*
