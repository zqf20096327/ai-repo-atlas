# takeshy/obsidian-local-llm-hub

⭐ 102 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/takeshy/obsidian-local-llm-hub) · 个人维护

**Obsidian 本地 AI 插件：聊天、RAG、MCP 与工作流全离线**

一个 Obsidian 插件，把 LLM 聊天、RAG 索引、MCP 服务器、工作流自动化、加密与编辑历史整合进本地环境，所有请求仅指向 localhost，聊天记录与索引保存在仓库内。核心是工作流自动化：用自然语言由 AI 生成工作流计划（plan→generate→review，YAML 解析失败自动重试），并提供 23 种节点的可视化编辑器、事件触发器与快捷键。通过 Ollama/LM Studio/vLLM/AnythingLLM 等本地服务接入模型；支持 function calling 的模型可直接读写笔记。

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

- 自然语言生成工作流，plan→review 流程带自动重试
- 23 种节点 / 12 类别的可视化工作流编辑器
- Vault Tools：function calling 模型直接执行 12 种笔记操作
- RAG 索引本地保存，支持 rag-sync 节点开机同步

## 适用场景

- 在公司禁止云端 API 的环境里用本地模型做笔记自动化
- 用事件触发器在启动时自动同步笔记到 RAG 索引
- 通过语音输入和朗读与本地 LLM 对话

## 场景标签

`聊天机器人` `知识库管理` `RAG` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Local LLM Hub brings the full power of Gemini Helper's workflow automation, RAG, MCP integration, and agent skills t
> L11: Every byte stays on your machine. No API keys sent to the cloud. No vault contents uploaded anywhere. This isn't a 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `28183639afc3` · [字段定义](../../DATASET.md)*
