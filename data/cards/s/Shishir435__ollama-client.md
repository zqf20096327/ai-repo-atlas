# Shishir435/ollama-client

⭐ 75 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Shishir435/ollama-client) · [官网](https://www.ollamaclient.in) · 个人维护

**浏览器侧边栏扩展：与本地 Ollama 等 LLM 对话**

浏览器扩展（Chrome Web Store 与 Firefox Add-on 均有发布），在侧边栏与本地/自托管模型服务器对话，聊天记录、文件与嵌入数据保存在本机，无遥测。内置 Ollama、LM Studio、llama.cpp 三种本地后端，可添加任意 OpenAI 兼容服务与 Anthropic 作为自定义 provider；支持流式输出、停止/编辑/分支、本地 RAG（混合关键词+向量检索，离线嵌入打包在扩展内）、附加标签页/文件/图片作为上下文、可选 SearXNG 等私有网页搜索。附带可选 olc CLI 简化 Ollama 启动配置，需 Node.js 22.12+。开发可 git clone 后用 pnpm 构建。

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

- 内置 Ollama、LM Studio、llama.cpp 后端，支持任意 OpenAI 兼容服务与 Anthropic 自定义 provider
- 本地 RAG：混合关键词+向量检索，离线嵌入打包在扩展内
- 浏览器上下文：附加标签页、选中文本、文件或图片，具备工具能力的模型可读取当前标签页
- 可选 olc CLI 自动配置 Ollama 访问，并可经 Docker 启动本地 SearXNG 私有搜索

## 适用场景

- 在浏览器侧边栏直接与本地部署的大模型对话
- 对本地文档做检索增强问答而不上传数据
- 在任意网页划选文本即时发送给模型提问

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: A browser side panel for chatting with local and self-hosted LLMs. Your chats, files and embeddings stay on your mac
> L24: - **Providers:** Ollama, LM Studio and llama.cpp built in; vLLM, LocalAI, KoboldCPP or any OpenAI-compatible server

## 星数曲线

```mermaid
xychart-beta
    title "Shishir435/ollama-client 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-17"]
    y-axis "stars" 73 --> 77
    line [74, 75, 76, 75, 75]
```

2026-11-18 74 → 2026-12-17 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1d8fc0ef16d4` · [字段定义](../../DATASET.md)*
