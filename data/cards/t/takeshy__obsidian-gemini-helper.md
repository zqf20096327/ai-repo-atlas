# takeshy/obsidian-gemini-helper

⭐ 122 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/takeshy/obsidian-gemini-helper) · 个人维护

**给 Obsidian 用户的免费 Gemini AI 助手插件：聊天/工作流/RAG**

面向 Obsidian 的开源插件，接入 Google Gemini 提供 AI Chat、可视化节点编辑器驱动的多步工作流自动化（26 种节点）、基于 RAG 的库内语义检索与 OKF 知识源加载。支持流式回复、附件、斜杠命令模板、可复用 Agent 技能（含外部技能仓库安装）、MCP 工具调用、本体规则检查、Gemini Live 实时语音对话与朗读。需要 Google Gemini API key（免费或付费），免费 key 有速率与 RAG 同步限制，图像生成需付费 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Chat 集成 Obsidian vault 操作，支持流式回复与斜杠命令模板
- 可视化节点编辑器构建多步工作流（26 种节点类型）并支持 MCP 工具
- 基于 RAG 的 vault 语义检索与 OKF 开放知识格式知识源
- Gemini Live 实时语音对话、朗读与本体规则检查

## 适用场景

- 在 Obsidian 笔记库中直接与 Gemini 对话并引用库内笔记/PDF
- 用可视化工作流自动化多步笔记处理任务
- 对整个 vault 做语义搜索与知识问答
- 通过语音实时对话执行聊天技能与工作流

## 场景标签

`工作流自动化` `AI 助手` `语音 Agent` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Free and open-source** AI assistant for Obsidian with **Chat**, **Workflow Automation**, and **RAG** powered by Go
> L17: - **RAG** - Retrieval-Augmented Generation for intelligent search across your vault
> L30: This plugin requires a Google Gemini API key. You can choose between:

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-gemini-helper 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-17", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 116 --> 124
    line [117, 119, 120, 121, 122, 123, 122, 122]
```

2026-12-03 117 → 2027-01-01 122（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `fa3f11f732ec` · [字段定义](../../DATASET.md)*
