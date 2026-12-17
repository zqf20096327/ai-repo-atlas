# takeshy/obsidian-local-llm-hub

⭐ 104 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/takeshy/obsidian-local-llm-hub) · 个人维护

**Obsidian 本地 LLM 插件：聊天、RAG、MCP、工作流全本地运行**

面向在公司云 API 被安全策略限制的用户，该 Obsidian 插件将 LLM 聊天、RAG、MCP 服务器集成与工作流自动化完全置于本地运行：聊天历史存为 Markdown，RAG 索引存于工作区，LLM 请求仅发往 localhost（Ollama/LM Studio/vLLM/AnythingLLM）。核心是工作流引擎：用自然语言由 AI 生成工作流（plan→generate→review 流程，YAML 解析失败自动重试最多 2 次），提供 23 种节点类型的可视化编辑器、事件触发器与快捷键。聊天支持流式输出、@ 提及笔记、PDF 附件、语音朗读与听写，支持 function calling 的模型可通过 13 个 vault 工具直接操作笔记。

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

- 自然语言生成工作流与技能，AI 修改走 plan→generate→review 流程
- 23 种节点类型、12 类别的可视化工作流编辑器与事件触发器
- 13 个 vault 工具（function calling）直接读写、搜索笔记
- 语音朗读、听写集成与 RAG 索引同步工作流示例

## 适用场景

- 公司禁止云 API 时在 Obsidian 内使用 AI 笔记自动化
- 让本地模型通过 vault 工具直接创建和整理笔记
- 设置启动时自动同步笔记到 RAG 索引的工作流
- 与本地 LLM 进行语音对话

## 场景标签

`工作流自动化` `RAG` `知识库管理` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L5: Local LLM Hub brings the full power of Gemini Helper's workflow automation, RAG, MCP integration, and agent skills t
> L11: Every byte stays on your machine. No API keys sent to the cloud. No vault contents uploaded anywhere. This isn't a 
> L125: Streaming chat with your local LLM. Thinking display, file attachments, `@` mentions for vault notes, multiple ses

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-local-llm-hub 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-17"]
    y-axis "stars" 94 --> 105
    line [95, 96, 97, 98, 100, 101, 102, 103, 104, 104]
```

2026-11-18 95 → 2026-12-17 104（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `36dd98454ead` · [字段定义](../../DATASET.md)*
