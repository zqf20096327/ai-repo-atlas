# takeshy/obsidian-local-llm-hub

⭐ 104 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/takeshy/obsidian-local-llm-hub) · 个人维护

**Obsidian 本地 LLM 插件：全离线聊天、RAG、MCP 与工作流自动化**

面向受企业安全策略限制、无法使用云端 API 的 Obsidian 用户的本地 AI 插件：以本地 LLM 服务器（Ollama/LM Studio/vLLM/AnythingLLM）为后端，提供流式聊天、Vault 笔记工具（function calling）、RAG 索引与检索、MCP 服务器接入（本地 stdio 子进程）、自然语言生成工作流与技能（plan→generate→review 流程）、可视化节点编辑器（25 种节点）、事件触发器与执行历史。聊天记录存为 Vault Markdown，加密在本地完成；无云端依赖。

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

- AI 以自然语言生成与修改工作流/技能，含 plan-review 循环与 YAML 解析错误自动重试
- 25 种节点类型的可视化工作流编辑器，支持事件触发与快捷键
- Vault 工具（function calling）：读写笔记、搜索、执行 JavaScript 等 14 个函数
- RAG 索引本地嵌入，支持 rag-sync 节点启动时自动同步

## 适用场景

- 在公司环境内使用完全本地的 AI 笔记助手与聊天
- 用自然语言把重复性笔记操作固化成自动化工作流
- 对个人 Vault 笔记做本地检索问答（RAG）
- 接入本地 MCP 服务器扩展插件能力

## 场景标签

`工作流自动化` `知识库管理` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L5: Local LLM Hub brings the full power of Gemini Helper's workflow automation, RAG, MCP integration, and agent skills t
> L125: ## AI Chat
> L157: ### Vault Tools (Function Calling)

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-local-llm-hub 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-27"]
    y-axis "stars" 99 --> 105
    line [100, 101, 102, 103, 104, 104]
```

2026-11-28 100 → 2026-12-27 104（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `003114e34fa0` · [字段定义](../../DATASET.md)*
