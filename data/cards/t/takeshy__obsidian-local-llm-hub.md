# takeshy/obsidian-local-llm-hub

⭐ 104 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/takeshy/obsidian-local-llm-hub) · 个人维护

**Obsidian 本地 LLM 插件：聊天、RAG、工作流自动化**

面向受企业安全策略限制、无法使用云 API 的 Obsidian 用户，以插件形式提供完全本地运行的 AI 能力：流式聊天、`@` 引用笔记、Vault 工具（function calling 操作笔记）、RAG 索引、MCP 本地子进程接入，以及核心的自然语言生成/修改工作流（含计划→生成→复审流程、YAML 解析失败自动重试）。数据全部留在本地：聊天记录存 Markdown、RAG 索引存本地嵌入、LLM 请求仅走 localhost。依赖 Ollama/LM Studio/vLLM/AnythingLLM 等本地 LLM 服务器；工具调用需要支持 function calling 的模型。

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

- 自然语言创建/修改工作流与技能，含计划复审与 YAML 错误自动重试
- 23 种节点、12 类别的可视化工作流编辑器与事件触发器
- Vault 工具：模型可直接读/写/搜索笔记（需 function calling 模型）
- 聊天、RAG、MCP 服务器全部仅走 localhost，数据不出本机

## 适用场景

- 公司禁用云 API 时在 Obsidian 中继续使用 AI 笔记自动化
- 让模型通过 function calling 直接整理和检索我的笔记库
- 对启动、文件变动等事件自动运行 RAG 同步等工作流

## 场景标签

`工作流自动化` `RAG` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Local LLM Hub for Obsidian
> L5: Local LLM Hub brings the full power of Gemini Helper's workflow automation, RAG, MCP integration, and agent skills t
> L17: |LLM requests|`localhost` only (Ollama / LM Studio / vLLM / AnythingLLM)|

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-local-llm-hub 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-24"]
    y-axis "stars" 96 --> 105
    line [97, 98, 100, 101, 102, 103, 104, 104]
```

2026-11-25 97 → 2026-12-24 104（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6b8ec67d68e0` · [字段定义](../../DATASET.md)*
