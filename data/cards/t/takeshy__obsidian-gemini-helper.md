# takeshy/obsidian-gemini-helper

⭐ 119 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/takeshy/obsidian-gemini-helper) · 个人维护

**Obsidian 笔记用户的免费 AI 助手插件：聊天、工作流与 RAG 检索**

面向 Obsidian 的开源 AI 插件，基于 Google Gemini API 提供三类核心功能：流式聊天（含语音输入与朗读、斜杠命令模板、@ 引用笔记与 PDF）、可视化节点编辑器构建的多步工作流（24 种节点类型、支持 MCP 工具）、以及跨 vault 的 RAG 检索。需要用户自备 Google Gemini API key（免费或付费，功能随 key 类型有差异，如图像生成仅付费 key 可用）。提供聊天记录加密、AI 文件夹访问限制、编辑历史 diff 回溯等机制，桌面与移动端可用。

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

- 流式 AI 聊天：文件附件、斜杠命令模板、@ 引用笔记/PDF
- 可视化工作流构建器：24 种节点类型，支持 MCP 工具与 UI 资源渲染
- 基于 RAG 的 vault 智能检索与 OKF 开放知识格式文档加载
- 聊天记录加密、AI 文件夹访问限制、AI 改动 diff 历史回溯

## 适用场景

- 在 Obsidian 笔记中直接与 Gemini 对话并引用 vault 内笔记
- 用节点编辑器把多步 AI 任务串成自动化工作流
- 对整个知识库做语义检索（RAG）
- 用 Gemini Live 进行语音对话并生成转录笔记

## 场景标签

`工作流自动化` `AI 助手` `图像生成` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Free and open-source** AI assistant for Obsidian with **Chat**, **Workflow Automation**, and **RAG** powered by Go
> L17: - **RAG** - Retrieval-Augmented Generation for intelligent search across your vault
> L15: - **Workflow Builder** - Automate multi-step tasks with visual node editor and 24 node types

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-gemini-helper 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-14", "2026-12-05", "2026-12-07"]
    y-axis "stars" 116 --> 120
    line [118, 117, 119, 119]
```

2026-11-07 118 → 2026-12-07 119（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 low · 依据 README sha `c818463c680d` · [字段定义](../../DATASET.md)*
