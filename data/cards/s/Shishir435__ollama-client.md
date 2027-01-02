# Shishir435/ollama-client

⭐ 76 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Shishir435/ollama-client) · [官网](https://www.ollamaclient.in) · 个人维护

**浏览器侧边栏 AI 助手，连接本地模型随时提问当前网页**

一个 Chrome/Firefox 扩展，在任何网页打开侧边栏与本地模型对话：内置接入 Ollama、LM Studio、llama.cpp，也可配置 OpenAI/Anthropic/OpenRouter 自定义提供方并粘贴 API key。支持流式聊天、文件本地 RAG（混合检索+离线嵌入）、标签页/选中文本附加、长文与视频总结、可选 SearXNG 私有搜索。聊天与嵌入数据仅存本机，无遥测。普通用户从应用商店安装，开发者可 pnpm 源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Ollama/LM Studio/llama.cpp，支持任意 OpenAI 兼容服务器及 Anthropic 自定义提供方
- 本地 RAG：混合关键词+向量检索，扩展内置离线嵌入模型
- 视频笔记：本地搜索字幕、生成总结与章节（YouTube/Udemy/Coursera）
- olc CLI 一键启动已配置访问权限的 Ollama，并用 Docker 托管 SearXNG 私有搜索

## 适用场景

- 阅读网页时直接向本地模型提问当前内容
- 对本地文档建知识库并做检索问答
- 总结长文章和视频课程并生成分章笔记
- 不依赖云服务、数据不出本机的浏览场景助手

## 场景标签

`聊天机器人` `AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: A local AI sidebar for any web page. Ask about what you are reading with Ollama, LM Studio, llama.cpp or your own AP
> L26: - **Providers:** Ollama, LM Studio and llama.cpp built in; vLLM, LocalAI, KoboldCPP or any OpenAI-compatible server
> L27: - **Local RAG** over your files: hybrid keyword + vector search, with offline embeddings bundled in the extension.

## 星数曲线

```mermaid
xychart-beta
    title "Shishir435/ollama-client 星数(近 3 点)"
    x-axis ["2026-12-03", "2027-01-01", "2027-01-02"]
    y-axis "stars" 74 --> 77
    line [75, 76, 76]
```

2026-12-03 75 → 2027-01-02 76（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `65b2f2c92100` · [字段定义](../../DATASET.md)*
