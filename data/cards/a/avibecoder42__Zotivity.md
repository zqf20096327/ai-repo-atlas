# avibecoder42/Zotivity

⭐ 27 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/avibecoder42/Zotivity) · 个人维护

**配合 Zotero 的桌面研究工具：检索、问答与带核验的文献综述**

面向 Zotero 用户的桌面应用（前名 ZotLLM），按项目组织知识语料库：读取语料中的 PDF/Word 等文本并在本地索引页码，支持数据库检索到 PRISMA 流程图的筛选流程、仅基于检索片段作答且引用可点击跳转到原文页码、以及对每条引用和逐字引文对照 PDF 核验的文献综述。语言模型经 API 自选（Claude/GPT/Gemini/DeepSeek/Mistral）或经 Ollama 本地运行，嵌入模型内置 llama.cpp。仅提供 Windows 安装包，macOS/Linux 路径已准备；安装包未签名，SmartScreen 会告警。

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

- 引用带页码，点击可打开 PDF 原文对应段落
- 文献综述中每条引用和逐字引文对照 PDF 自动核验
- 嵌入模型内置 llama.cpp 本地运行，含精选模型目录
- 数据库检索流程含 RIS 导入、去重池与 PRISMA 式流程图

## 适用场景

- 把 Zotero 文献库建成可问答的知识语料库
- 系统性综述中记录检索、筛选与全文获取流程
- 核查综述草稿中的引用是否真存在于原文
- 向自己的文献提问，包括询问 PDF 中的图表内容

## 场景标签

`RAG` `语义搜索` `科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L11: **Zotivity** (formerly ZotLLM) is a desktop application that works alongside Zotero and enables **comprehensive sch
> L27: Language models are your choice: **Claude, ChatGPT (OpenAI), Gemini, DeepSeek, Mistral** via API, or local models v

## 星数曲线

```mermaid
xychart-beta
    title "avibecoder42/Zotivity 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-20 27 → 2026-12-19 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `71bb97663055` · [字段定义](../../DATASET.md)*
