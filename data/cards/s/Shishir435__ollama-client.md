# Shishir435/ollama-client

⭐ 75 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Shishir435/ollama-client) · [官网](https://www.ollamaclient.in) · 个人维护

**本地优先的浏览器 AI 侧边栏扩展，连接本地模型服务**

面向 Chrome/Firefox 的 AI 侧边栏扩展，接入 Ollama、LM Studio、llama.cpp 等本地模型服务或用户自有 API key，数据存储在本机。提供流式对话、文件本地 RAG（混合检索与离线嵌入）、网页上下文附加、页面语义查找、可选网络搜索、视觉输入、视频笔记（字幕摘要与章节生成）及工作区管理。支持本地推理模式限制云端模型；开发需 git clone 后以 pnpm 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Ollama、LM Studio、llama.cpp，支持任意 OpenAI 兼容服务器作为自定义 provider
- 本地 RAG：混合关键词+向量检索，扩展内置离线嵌入
- 视频笔记：本地搜索字幕并生成摘要与章节，可导出 Markdown
- olc CLI 一键配置 Ollama 并管理 SearXNG 私有网络搜索容器

## 适用场景

- 在任意网页侧边栏中与本地模型对话问答
- 对个人文件做本地知识库检索问答
- 为 YouTube/Udemy 课程视频生成摘要与章节笔记
- 通过 SearXNG 实现本地化私有网络搜索

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: A local AI sidebar for any web page. Ask about what you are reading with Ollama, LM Studio, llama.cpp or your own AP
> L24: - **Providers:** Ollama, LM Studio and llama.cpp built in; vLLM, LocalAI, KoboldCPP or any OpenAI-compatible server
> L68: |Ollama|`http://localhost:11434`|

## 星数曲线

```mermaid
xychart-beta
    title "Shishir435/ollama-client 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 74 --> 76
    line [75, 75]
```

2026-11-28 75 → 2026-12-27 75（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `25af8354634d` · [字段定义](../../DATASET.md)*
