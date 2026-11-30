# takeshy/obsidian-gemini-helper

⭐ 117 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/takeshy/obsidian-gemini-helper) · 个人维护

**Obsidian 插件：提供 Gemini 驱动的聊天、工作流自动化与 RAG 搜索**

面向 Obsidian 用户的免费开源 AI 助手插件，接入 Google Gemini API（免费或付费 key）。核心功能包括：流式 AI 聊天（支持文件附件、@ 引用笔记与 PDF、斜杠命令模板）、可视化节点编辑器构建的多步骤工作流（24 种节点类型）、跨 vault 的 RAG 检索、OKF 知识源加载，以及函数调用形式的 vault 操作（读/建/改/删/搜索笔记）。支持 Gemini Live 实时语音对话、聊天记录加密、AI 修改的 diff 追踪与文件夹访问限制，桌面与移动端均可用。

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

- AI 聊天支持 @ 引用 vault 笔记与 PDF，模型按行/页范围读取以控制 token
- 可视化 Workflow Builder 提供 24 种节点类型，并支持 MCP 工具
- RAG 全库检索与 OKF 知识源按需文档加载
- 14 种 vault 操作工具（读取/编辑/删除/搜索等）带确认对话框

## 适用场景

- 在笔记库内直接与 Gemini 对话并让它读写笔记
- 批量整理、重写或生成 vault 中的 Markdown 笔记
- 对个人知识库做语义搜索（RAG）
- 用可视化节点编排多步骤自动化任务

## 场景标签

`工作流自动化` `AI 助手` `语音 Agent` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Free and open-source** AI assistant for Obsidian with **Chat**, **Workflow Automation**, and **RAG** powered by Go
> L17: - **RAG** - Retrieval-Augmented Generation for intelligent search across your vault
> L131: The AI can interact with your vault using these tools:

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-gemini-helper 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-02", "2026-11-14", "2026-11-30"]
    y-axis "stars" 116 --> 119
    line [118, 117, 118, 117, 117]
```

2026-10-28 118 → 2026-11-30 117（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 low · 依据 README sha `ce21281b73e4` · [字段定义](../../DATASET.md)*
