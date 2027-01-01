# takeshy/obsidian-local-llm-hub

⭐ 104 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/takeshy/obsidian-local-llm-hub) · 个人维护

**Obsidian 本地 LLM 插件：无云依赖的笔记 AI 中心**

Obsidian 插件，将 LLM 对话、RAG、MCP 服务器集成与工作流自动化完全运行在本地：聊天历史存于 vault Markdown、RAG 索引为本地嵌入、LLM 请求仅发往 localhost。提供自然语言生成/修改工作流的 AI 流程（plan→generate→review）、25 类节点可视化编辑器、事件触发器，以及语音朗读、听写与 Vault 工具（function calling）读写笔记。面向安全策略禁止云端 API 的企业用户与注重隐私的 Obsidian 用户。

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

- 工作流自动化：自然语言生成、plan→review 流程与 25 类节点可视化编辑
- 本地 RAG 索引与 rag-sync 节点，启动时自动同步
- Vault 工具（function calling）：read_note/create_note/search_notes 等 15 个操作
- 语音朗读、听写发送与 speech-popup 语音对话集成

## 适用场景

- 在公司禁用云端 API 的环境下使用 AI 笔记自动化
- 让本地模型通过 function calling 读写和检索 vault 笔记
- 用事件触发器在启动时自动同步 RAG 索引
- 通过语音与本地 LLM 进行免手操对话

## 场景标签

`工作流自动化` `知识库管理` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L5: Local LLM Hub brings the full power of Gemini Helper's workflow automation, RAG, MCP integration, and agent skills t
> L17: |LLM requests|`localhost` only (Ollama / LM Studio / vLLM / AnythingLLM)|
> L125: ## AI Chat

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-local-llm-hub 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-14", "2027-01-01"]
    y-axis "stars" 100 --> 105
    line [101, 102, 103, 104, 104]
```

2026-12-02 101 → 2027-01-01 104（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `a28ede1a310a` · [字段定义](../../DATASET.md)*
