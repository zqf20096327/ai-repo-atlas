# takeshy/obsidian-local-llm-hub

⭐ 103 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/takeshy/obsidian-local-llm-hub) · 个人维护

**全本地 Obsidian AI 插件：本地 LLM 聊天、RAG、工作流自动化**

面向无法使用云端 API 的 Obsidian 用户的本地 AI 插件：所有 LLM 请求仅发往 localhost（Ollama/LM Studio/vLLM/AnythingLLM），聊天记录存为 vault 内 Markdown，RAG 索引为本地嵌入。核心是自然语言生成工作流（plan→generate→review 流程，无效 YAML 自动重试）、23 类节点的可视化编辑器、事件触发与快捷键。另提供流式聊天、`@` 笔记引用、Vault 工具函数调用、语音输入/朗读、MCP（stdio 子进程）与本地加密，支持与其他插件的 Dashboard/Discussion 集成。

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

- 自然语言生成/修改工作流与 agent 技能，含 plan→generate→review 与 YAML 解析错误自动重试
- 23 种节点类型的可视化工作流编辑器，支持事件触发、快捷键与执行历史
- 本地 RAG（rag-sync 节点、启动时同步索引）与流式聊天、`@` 笔记引用
- Vault 工具函数调用（read_note/create_note 等 13 个）与本地语音输入/朗读

## 适用场景

- 公司安全策略禁止云端 API 时在笔记中继续使用 AI 自动化
- 用自然语言把重复笔记操作固化为可触发的工作流
- 对整个 vault 笔记做本地 RAG 检索问答
- 通过 function calling 让本地模型直接读写和管理笔记

## 场景标签

`工作流自动化` `知识库管理` `RAG` `文档问答` · 领域:效率与自动化

## 证据(README 行号)

> L5: Local LLM Hub brings the full power of Gemini Helper's workflow automation, RAG, MCP integration, and agent skills t
> L17: |LLM requests|`localhost` only (Ollama / LM Studio / vLLM / AnythingLLM)|

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-local-llm-hub 星数(近 11 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-12"]
    y-axis "stars" 91 --> 104
    line [92, 94, 95, 96, 97, 98, 100, 101, 102, 103, 103]
```

2026-11-13 92 → 2026-12-12 103（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `3f555a8689b3` · [字段定义](../../DATASET.md)*
