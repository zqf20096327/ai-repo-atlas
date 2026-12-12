# takeshy/obsidian-gemini-helper

⭐ 120 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/takeshy/obsidian-gemini-helper) · 个人维护

**给 Obsidian 用户的 Gemini 驱动 AI 助手插件：聊天、工作流自动化与 RAG**

Obsidian 插件，提供基于 Google Gemini 的 AI 聊天（流式输出、文件附件、斜杠命令、@ 引用笔记）、可视化节点编辑器构建的多步工作流自动化（24 种节点类型）、跨 vault 的 RAG 检索，以及 Gemini Live 实时语音对话与朗读。支持 MCP 工具、外部技能安装、AI 可读文件夹限制、聊天记录加密与 AI 修改的 diff 追踪。需要 Google Gemini API key（免费或付费），免费 key 在 RAG 同步与图像生成等功能上有限制。支持桌面与移动端。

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

- AI Chat 集成 vault 操作：read_note/create_note 等函数调用工具（带确认对话框）
- 可视化工作流构建器（24 种节点类型）与 MCP 工具支持
- RAG 语义检索与 OKF 知识源按需加载
- Gemini Live 实时语音对话、朗读与技能系统

## 适用场景

- 在 Obsidian 中用 AI 聊天读写、编辑和整理笔记
- 用可视化工作流自动化多步骤知识任务
- 对整个 vault 做语义检索问答（RAG）
- 通过语音与 AI 实时对话并自动转录进聊天记录

## 场景标签

`AI 助手` `RAG` `工作流自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Free and open-source** AI assistant for Obsidian with **Chat**, **Workflow Automation**, and **RAG** powered by Go
> L17: - **RAG** - Retrieval-Augmented Generation for intelligent search across your vault
> L49: The AI Chat feature provides an interactive conversation interface with Google Gemini, integrated with your Obsidia

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-gemini-helper 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-12-05", "2026-12-10", "2026-12-12"]
    y-axis "stars" 116 --> 121
    line [118, 117, 119, 120, 120]
```

2026-11-13 118 → 2026-12-12 120（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `ec29187e8b36` · [字段定义](../../DATASET.md)*
