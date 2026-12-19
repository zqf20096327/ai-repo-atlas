# takeshy/obsidian-local-llm-hub

⭐ 104 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/takeshy/obsidian-local-llm-hub) · 个人维护

**Obsidian 本地 LLM 插件：本地聊天/RAG/工作流自动化**

面向在无云环境下使用 Obsidian 的用户，将本地 LLM 接入笔记库：提供流式聊天、@ 笔记引用、基于本地嵌入的 RAG 索引、23 种节点的可视化工作流编辑器（支持 AI 生成/修改工作流、事件触发、快捷键）、MCP 服务器（本地 stdio 子进程）、Vault 工具函数调用（读取/创建/更新/搜索笔记等 13 个工具）、语音输入与朗读。聊天记录存为 Markdown，请求仅发送至 localhost。需要用户自行运行 Ollama/LM Studio/vLLM/AnythingLLM 等本地服务；PDF 扫描页需文本层。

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

- 纯本地架构：聊天、RAG 索引、LLM 请求、MCP 均不离开本机
- 23 种节点、12 类别的可视化工作流编辑器，AI 生成带 plan→review 流程与 YAML 解析重试
- Vault 工具函数调用：13 个笔记读写/搜索工具，支持行/页范围读取
- 支持语音输入、朗读与语音对话（配合 speech-popup）

## 适用场景

- 公司禁止云 API 时在 Obsidian 中使用 AI 笔记自动化
- 对笔记库建 RAG 索引并按事件自动同步
- 让本地模型通过函数调用直接读写、搜索笔记
- 用自然语言描述并让 AI 生成可复用的工作流

## 场景标签

`聊天机器人` `RAG` `工作流自动化` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L5: Local LLM Hub brings the full power of Gemini Helper's workflow automation, RAG, MCP integration, and agent skills t
> L125: Streaming chat with your local LLM. Thinking display, file attachments, `@` mentions for vault notes, multiple ses
> L157: Models with function calling support (Qwen, Llama 3.1+, Mistral) can directly interact with your vault:

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-local-llm-hub 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-19"]
    y-axis "stars" 95 --> 105
    line [96, 97, 98, 100, 101, 102, 103, 104, 104]
```

2026-11-20 96 → 2026-12-19 104（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `36263f2b20ed` · [字段定义](../../DATASET.md)*
