# Shishir435/ollama-client

⭐ 75 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Shishir435/ollama-client) · [官网](https://www.ollamaclient.in) · 个人维护

**浏览器侧栏扩展：本地连接 Ollama 等运行时聊天**

以浏览器侧栏形式运行的开源扩展，让用户在本机与 Ollama、LM Studio、llama.cpp 等本地模型服务器对话，数据与嵌入保留在本地。提供流式输出、停止/重新生成、本地 RAG（关键词+向量混合检索，离线嵌入内置于扩展）、标签页上下文附加、模型切换，并支持将 vLLM、LocalAI 或任意 OpenAI 兼容服务及 Anthropic 配置为自定义 provider。通过 Chrome Web Store 或 Firefox Add-ons 安装，另附可选的 olc CLI 启动 Ollama 与本地 SearXNG。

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

- 内置 Ollama、LM Studio、llama.cpp 支持，可添加任意 OpenAI 兼容服务与 Anthropic 为自定义 provider
- 本地 RAG：关键词+向量混合检索，离线嵌入随扩展打包
- 浏览器上下文：附加标签页、选中文本、文件或图像；支持工具型模型读取当前标签页
- Privacy screen 可查看、备份或清除全部本地存储，无遥测

## 适用场景

- 在浏览器侧栏中与本机运行的本地 LLM 对话
- 对本地文件做检索问答（RAG）
- 总结 YouTube/Udemy/Coursera 字幕并生成章节

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: A browser side panel for chatting with local and self-hosted LLMs. Your chats, files and embeddings stay on your mac
> L18: 2. Start a model server — Ollama, LM Studio or llama.cpp. For Ollama, `olc` does the setup for you.
> L24: - **Providers:** Ollama, LM Studio and llama.cpp built in; vLLM, LocalAI, KoboldCPP or any OpenAI-compatible server

## 星数曲线

```mermaid
xychart-beta
    title "Shishir435/ollama-client 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-20"]
    y-axis "stars" 73 --> 77
    line [74, 75, 76, 75, 75]
```

2026-11-21 74 → 2026-12-20 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `d43260a3e7e6` · [字段定义](../../DATASET.md)*
