# takeshy/obsidian-local-llm-hub

⭐ 104 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/takeshy/obsidian-local-llm-hub) · 个人维护

**面向 Obsidian 用户的本地 LLM 插件：聊天、RAG、MCP 全离线运行**

一个 Obsidian 插件，在完全本地环境下提供 LLM 聊天、RAG 索引、MCP 服务器（stdio 子进程）、工作流自动化与 agent 技能功能，聊天记录与 RAG 索引均存于用户 vault 内。核心的工作流功能支持用自然语言描述并由 AI 生成 YAML 工作流/技能，含计划→生成→审查流程与解析错误自动重试；提供 23 种节点类型的可视化编辑器、事件触发器与快捷键。需用户自行配置本地 LLM 服务器（如 Ollama/LM Studio），Vault 工具的 function calling 需要支持工具调用的模型。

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

- 自然语言生成工作流与 SKILL.md，含计划-审查-重试流程
- 23 种节点类型的可视化工作流编辑器与事件触发器
- Vault Tools function calling：读写笔记、搜索、执行 JavaScript 等 13 个工具
- 流式聊天、@ 笔记引用、RAG 同步、语音输入与朗读

## 适用场景

- 公司禁用云端 API 时在 Obsidian 内做 AI 笔记自动化
- 对 vault 笔记建 RAG 索引并本地检索问答
- 用事件触发器在启动时自动同步 RAG 索引
- 让本地模型直接读写和整理我的笔记库

## 场景标签

`聊天机器人` `知识库管理` `RAG` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Local LLM Hub brings the full power of Gemini Helper's workflow automation, RAG, MCP integration, and agent skills t
> L125: Streaming chat with your local LLM. Thinking display, file attachments, `@` mentions for vault notes, multiple ses

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-local-llm-hub 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-25"]
    y-axis "stars" 96 --> 105
    line [97, 98, 100, 101, 102, 103, 104, 104]
```

2026-11-26 97 → 2026-12-25 104（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `12fe7f26bfed` · [字段定义](../../DATASET.md)*
