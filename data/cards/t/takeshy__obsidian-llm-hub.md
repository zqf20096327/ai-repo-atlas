# takeshy/obsidian-llm-hub

⭐ 48 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/takeshy/obsidian-llm-hub) · 个人维护

**Obsidian 插件：多后端 AI 聊天、工作流自动化与语义搜索**

面向 Obsidian 用户的免费开源 AI 助手插件，提供聊天、可视化节点工作流（25 种节点）与本地向量语义搜索（RAG）。通过统一的 Provider 表接入 Gemini、OpenAI、Anthropic、OpenRouter、Grok、OpenCode Zen/Go、本地 LLM（Ollama/LM Studio/vLLM/AnythingLLM）及 CLI 工具，各后端在流式输出、function calling、联网搜索、图像生成等能力上支持程度不同。还提供语音对话、笔记读写工具、编辑历史 diff 追踪、聊天历史密码加密；语音对话依赖外部 speech-popup 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Provider 支持：云 API、本地 LLM 与 CLI 后端可同时配置并随时切换
- 可视化节点编辑器工作流自动化（25 种节点类型）
- 本地向量语义搜索，含独立搜索标签页与 PDF 预览
- AI 笔记编辑历史追踪与 diff 恢复，聊天记录可密码加密

## 适用场景

- 在 Obsidian 笔记库内直接与多个 LLM 提供商对话
- 用节点编辑器自动化多步骤笔记处理任务
- 对个人笔记库和 PDF 做本地语义检索并接入聊天
- 通过 Claude Code/Codex 等 CLI 以账号而非 API key 使用模型

## 场景标签

`聊天机器人` `工作流自动化` `RAG` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Free and open-source** AI assistant for Obsidian with **Chat**, **Workflow Automation**, and **Semantic Search (RA
> L26: |Provider|Chat|Vault Tools|Web Search|Image Gen|RAG|

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-llm-hub 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-17", "2026-12-19"]
    y-axis "stars" 40 --> 49
    line [41, 43, 44, 45, 46, 47, 48, 48]
```

2026-11-20 41 → 2026-12-19 48（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `3692a54ec5cd` · [字段定义](../../DATASET.md)*
