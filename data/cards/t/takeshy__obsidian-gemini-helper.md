# takeshy/obsidian-gemini-helper

⭐ 123 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/takeshy/obsidian-gemini-helper) · 个人维护

**Obsidian 的 Gemini 插件：笔记库内 AI 聊天、工作流与 RAG 检索**

面向 Obsidian 用户的开源插件，接入 Google Gemini API 提供流式聊天、语音对话（Gemini Live）、跨笔记库的 RAG 语义检索、24 种节点的可视化工作流构建器，以及可版本化安装的 Agent 技能（内置与外部 llm-hub-skills 仓库）与 MCP 工具支持。支持桌面与移动端；聊天历史与工作流日志可加密，AI 改动有 diff 追踪。使用需自行获取 Gemini API key，免费 key 在 RAG 同步与图像生成等功能上有限制。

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

- AI 聊天：流式输出、文件附件、斜杠命令与 @ 文件引用
- RAG 检索：跨笔记库语义搜索，支持 OKF 开放知识格式包
- 工作流构建器：可视化节点编辑器，24 种节点类型
- Gemini Live 实时语音对话与朗读

## 适用场景

- 在 Obsidian 里对整个笔记库做语义搜索问答
- 用可视化工作流自动化多步笔记处理任务
- 通过语音与 AI 助手对话并让它写入笔记
- 为聊天安装可复用的 Agent 技能扩展

## 场景标签

`知识库管理` `RAG` `语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **Free and open-source** AI assistant for Obsidian with **Chat**, **Workflow Automation**, and **RAG** powered by Go
> L17: - **RAG** - Retrieval-Augmented Generation for intelligent search across your vault
> L50: The AI Chat feature provides an interactive conversation interface with Google Gemini, integrated with your Obsidia

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-gemini-helper 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-10", "2026-12-17", "2026-12-23", "2026-12-24"]
    y-axis "stars" 116 --> 124
    line [117, 119, 120, 121, 122, 123]
```

2026-11-25 117 → 2026-12-24 123（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `b65f407caf4e` · [字段定义](../../DATASET.md)*
