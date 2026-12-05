# takeshy/obsidian-local-llm-hub

⭐ 102 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/takeshy/obsidian-local-llm-hub) · 个人维护

**Obsidian 本地 AI 插件：本地 LLM 聊天、RAG 与工作流自动化**

一个 Obsidian 插件，将工作流自动化、RAG、MCP 集成与 agent skills 全部运行在本地环境：聊天历史存为 vault 内 Markdown，RAG 索引存本地，LLM 请求仅指向 localhost（Ollama / LM Studio / vLLM / AnythingLLM），MCP 服务器以本地 stdio 子进程运行。支持自然语言创建与修改工作流（plan→generate→review 流程，无效 YAML 自动重试）、23 种节点的可视化编辑器、事件触发与热键、带文件引用与 Vault 工具（function calling）的流式聊天、语音输入与朗读、本地加密文件与编辑历史。面向安全策略禁止云 API 的用户。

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

- 自然语言生成/修改工作流，含 plan→generate→review 流程与 YAML 解析错误自动重试
- 23 种节点、12 类别的可视化工作流编辑器，支持事件触发与热键
- 流式本地聊天：@ 笔记引用、附件、RAG、Vault 工具（12 个 function calling 工具）
- 语音输入、朗读、语音对话（配合 speech-popup 插件）与本地文件加密

## 适用场景

- 公司禁止云 API 时在笔记库中运行 AI 自动化
- 用自然语言把重复笔记操作建成可触发的工作流
- 对笔记内容做本地 RAG 问答
- 通过语音与本地下拉模型进行对话式笔记操作

## 场景标签

`工作流自动化` `RAG` `知识库管理` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L5: Local LLM Hub brings the full power of Gemini Helper's workflow automation, RAG, MCP integration, and agent skills t
> L125: Streaming chat with your local LLM. Thinking display, file attachments, `@` mentions for vault notes, multiple ses

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-local-llm-hub 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 88 --> 103
    line [92, 89, 92, 94, 95, 96, 97, 98, 100, 101, 102, 102]
```

2026-11-02 92 → 2026-12-05 102（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `5d677a457ee5` · [字段定义](../../DATASET.md)*
