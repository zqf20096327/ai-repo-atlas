# takeshy/obsidian-local-llm-hub

⭐ 104 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/takeshy/obsidian-local-llm-hub) · 个人维护

**面向 Obsidian 用户的本地 LLM 插件：聊天、RAG 与工作流自动化**

一个 Obsidian 插件，将 LLM 聊天、RAG、MCP 服务器、工作流自动化与代理技能整合到完全本地环境中，LLM 请求仅指向 localhost（Ollama/LM Studio/vLLM/AnythingLLM），聊天历史与 RAG 索引保存在本地 vault 与工作区文件夹。核心功能为用自然语言描述由 AI 生成与修改工作流（含 plan→generate→review 流程与 YAML 解析错误自动重试），提供 23 种节点的可视化编辑器、事件触发器与热键，并支持语音输入/朗读与 vault 工具函数调用。要求本地运行 LLM 服务器；部分 vault 工具需模型支持 tool calling。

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

- 自然语言生成与修改工作流/skill，含 plan→review 循环与 YAML 错误自动重试（最多 2 次）
- 23 种节点类型、12 类别的可视化工作流编辑器，支持启动/文件事件触发器与热键
- RAG 索引与聊天历史均保存在本地，LLM 请求仅发往 localhost
- 支持 function calling 的模型可通过 read_note/create_note 等 13 个 vault 工具操作笔记库

## 适用场景

- 在公司禁止云 API 的环境下在 Obsidian 中使用 AI 笔记自动化
- 用自然语言生成自动化工作流并按文件事件或启动时自动运行
- 对 vault 笔记建立 RAG 索引并与本地模型聊天问答
- 通过语音输入与朗读实现对话式笔记交互

## 场景标签

`工作流自动化` `RAG` `知识库管理` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L5: Local LLM Hub brings the full power of Gemini Helper's workflow automation, RAG, MCP integration, and agent skills t
> L123: ## AI Chat
> L125: Streaming chat with your local LLM. Thinking display, file attachments, `@` mentions for vault notes, multiple ses

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-local-llm-hub 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-21"]
    y-axis "stars" 96 --> 105
    line [97, 98, 100, 101, 102, 103, 104, 104]
```

2026-11-22 97 → 2026-12-21 104（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `4d1f917a7476` · [字段定义](../../DATASET.md)*
