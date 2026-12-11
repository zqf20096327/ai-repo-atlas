# Akshaysanthosh/absolute-memory

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/Akshaysanthosh/absolute-memory) · [官网](https://absolutememory.app) · 个人维护

**自托管个人记忆库：读完看过的内容可问答并逐句引用出处**

自托管的个人知识记忆系统，将文章、YouTube 视频、播客、PDF、截图、语音备忘、浏览器摘录与笔记统一转为带编号的文本段落，附时间戳。核心机制：全文检索开箱即用，配置嵌入模型后可按语义检索；问答仅基于已保存段落作答，每条结论附编号引用并可跳回原文/音视频对应时刻。内建 MCP 服务器供 Claude Desktop、Cursor 等客户端读取与写入。AI 默认关闭，阅读/高亮/检索/导入导出无需 AI 即可使用。许可为 PolyForm 非商业，商用需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一转为带时间戳的编号段落，引用可跳回原文或音频对应时刻
- 内建本地 MCP 服务器，提供 search_memory/ask_memory/save_url 等工具
- AI 可选且默认关闭，支持任意 OpenAI 兼容端点或 Ollama/LM Studio 本地模型
- 支持 Pocket/Instapaper/Omnivore/Readwise/Raindrop 等批量导入与 ZIP 导出

## 适用场景

- 把多年积累的阅读、视频与播客变成可检索可引用的资料库
- 对保存的内容提问，答案能定位到原句或原声时刻
- 通过 MCP 让桌面 AI 客户端检索自己的记忆库
- 在自托管环境中替代书签工具保存内容全文而非仅链接

## 场景标签

`知识库管理` `RAG` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L66: - **Answers with receipts.** Ask in plain language. The answer is written only from your saved passages, and each c
> L96: Capture: links, YouTube, podcasts, files, the extension, imports, the API, CLI and MCP. Understand: readable text, 
> L106: - **Bring your own model.** Chat and summaries use any OpenAI-compatible endpoint, such as OpenAI, DeepSeek or Ope

## 星数曲线

```mermaid
xychart-beta
    title "Akshaysanthosh/absolute-memory 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `cc2445586bc8` · [字段定义](../../DATASET.md)*
