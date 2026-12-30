# Alphainfix/AlphainZ

⭐ 15 · TypeScript · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Alphainfix/AlphainZ) · [官网](https://alphain.app/z/) · 个人维护 · 中文 README

**Zotero 内的文献研究助手：用自己的模型和 API key 问答与语义检索**

以 Zotero 7 插件形式安装的文献研究助手。将库中 PDF 分段嵌入建立向量索引，支持全文与插图的语义检索、选中段落/图表后提问，答案以卡片形式存入高亮批注并随 Zotero 同步；可写入高亮、笔记与标签，经 OpenAlex 检索文献，并通过 MCP 服务器向 Claude Desktop 等客户端开放库检索。模型经用户自备 API key 直连提供商或经 Ollama 本地运行，无中间服务器与账号。前端部分 fork 自 Beaver。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全文与插图的语义检索：PDF 分段嵌入，支持跨语言匹配（EmbeddingGemma 2 本地或 Gemini/OpenAI 云端）
- 答案精确到句子引用，点击定位到 PDF 并高亮；答案保存在高亮批注中随设备同步
- 内置 DeepSeek、OpenRouter、Zhipu、Gemini、OpenAI、Ollama，并可手动添加任意 OpenAI 兼容端点
- MCP 服务器桥接：其他客户端可检索库、按描述找图、读论文与笔记

## 适用场景

- 在自己的文献库里用语义搜索找相关段落和图表
- 选中论文段落或表格直接提问，答案留存在高亮处
- 让 AI 将高亮、笔记、标签写入 Zotero 并整理条目
- 通过 MCP 让 Claude Desktop 等客户端检索我的文献库

## 场景标签

`语义搜索` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L14: **Free and open source. Customize it your way.** AlphainZ is a research assistant inside Zotero. You chat
> L27: - **A vector index of your full texts.** Every PDF is split into passages and embedded, either by a cloud
> L114: Built in: DeepSeek, OpenRouter, Zhipu (BigModel), Google Gemini, OpenAI, and Ollama on your own computer.

## 星数曲线

```mermaid
xychart-beta
    title "Alphainfix/AlphainZ 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-21", "2026-12-30"]
    y-axis "stars" 10 --> 16
    line [11, 12, 13, 14, 15, 15]
```

2026-12-01 11 → 2026-12-30 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `64cccda86ee9` · [字段定义](../../DATASET.md)*
