# jjwheatley/mini-rag

⭐ 19 · TypeScript · MIT · 推送 2026-11-07 · [GitHub](https://github.com/jjwheatley/mini-rag) · 个人维护

**Obsidian 插件：用本地 LLM 对笔记做检索问答与摘要**

一个 Obsidian 桌面端社区插件，让用户在选中笔记或文件夹的上下文中与本地运行的大模型对话。工作流程：将笔记切块、生成向量嵌入、按语义检索最相关片段附在问题后发给模型。支持 Ollama 与 llama.cpp（llama-server）两种本地服务器作为后端，可配置专用嵌入模型、top-K 检索数、温度与磁盘嵌入缓存，缓存按内容哈希自动增量重建。提供流式输出、多轮对话、对话保存、分段摘要功能。全部请求只发往本机服务器，无遥测与账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对选中笔记/文件夹做分块、嵌入与语义检索的本地 RAG 对话
- 支持 Ollama 与 llama.cpp 两种本地服务器，可分别记住 URL 与模型
- 磁盘嵌入缓存按内容哈希增量更新，并自动写 .gitignore 防止提交
- 长文档分段摘要并合并，超长对话自动丢弃最早轮次

## 适用场景

- 在 Obsidian 中针对某篇笔记或整个文件夹向本地模型提问
- 对大量笔记生成分段摘要并追问细节
- 在完全离线、数据不出本机的环境下使用 RAG 问答

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: Mini-RAG lets you chat with a locally running LLM, in the context of selected Obsidian notes and folders. When you o
> L11: Everything runs on your machine, which is also why Mini-RAG is a desktop-only plugin.
> L121: Mini-RAG talks only to the servers you set up and choose in its settings, which run the AI models on your own mach

## 星数曲线

```mermaid
xychart-beta
    title "jjwheatley/mini-rag 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-26 18 → 2026-12-25 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ca913153d498` · [字段定义](../../DATASET.md)*
