# takeshy/obsidian-llm-hub

⭐ 48 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/takeshy/obsidian-llm-hub) · 个人维护

**面向 Obsidian 用户的笔记 AI 助手插件：对话、RAG 搜索与工作流自动化**

Obsidian 插件，为笔记库提供三类功能：与所选 LLM 提供商对话（含流式输出与语音实时对话）、本地向量语义搜索（RAG，含专用搜索页与 PDF 预览）、以及可视化节点编辑器构建多步工作流（27 种节点）。支持同时配置多个提供商并在聊天中切换，通过 function calling 让 AI 读取、写入、编辑笔记并保留 diff 编辑历史；可选密码加密聊天记录。CLI 后端（Claude Code/Codex CLI/Antigravity）仅需账号无需 API key；移动端为实验性支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多提供商聊天：Gemini/OpenAI/Anthropic/OpenRouter/Grok 及本地 LLM、CLI 后端
- 本地向量语义搜索（RAG）带专用搜索页与结果转入聊天
- 可视化工作流构建器，27 种节点类型自动化多步任务
- function calling 读写编辑笔记，带 diff 视图编辑历史与密码加密

## 适用场景

- 在 Obsidian 中与笔记对话并按语义检索整个库
- 用可视化工作流自动化重复的笔记处理任务
- 通过 Ollama/LM Studio 用本地模型处理私有笔记
- 用语音与 Gemini/OpenAI 实时对话并操作笔记

## 场景标签

`知识库管理` `RAG` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Free and open-source** AI assistant for Obsidian with **Chat**, **Workflow Automation**, and **Semantic Search (RA
> L7: > **Use any LLM provider:** Gemini, OpenAI, Anthropic, OpenRouter, Grok, OpenCode Zen / Go, local LLMs (Ollama, LM S
> L16: - **Semantic Search (RAG)** - Local vector search with dedicated search tab, PDF preview, and result-to-chat flow

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-llm-hub 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-17", "2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 43 --> 50
    line [44, 45, 46, 47, 48, 49, 48, 48]
```

2026-12-03 44 → 2027-01-02 48（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `99ef1d002c32` · [字段定义](../../DATASET.md)*
