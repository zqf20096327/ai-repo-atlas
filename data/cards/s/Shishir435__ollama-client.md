# Shishir435/ollama-client

⭐ 75 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Shishir435/ollama-client) · [官网](https://www.ollamaclient.in) · 个人维护

**浏览器侧边栏扩展：直接在浏览器中对话本地 LLM**

以浏览器侧边栏形式提供本地 LLM 聊天界面的扩展：内置 Ollama、LM Studio、llama.cpp 三个本地后端，支持任意 OpenAI 兼容服务器与 Anthropic 作为自定义 provider；提供流式输出、停止/重生成、分支编辑、本地 RAG（混合关键词+向量检索，离线嵌入内置）、标签页上下文附加、可选 web search，以及实验性的浏览器 agent。数据与聊天记录均存储本地。Chrome 系商店与 Firefox Add-ons 可安装，开发者可用 pnpm 从源码构建；可选 olc CLI（Node.js 22.12+）自动配置 Ollama 访问。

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

- 内置 Ollama / LM Studio / llama.cpp 后端，支持 OpenAI 兼容服务器与 Anthropic 自定义 provider
- 本地 RAG：混合关键词+向量检索，离线嵌入内置扩展
- 浏览器上下文：附加标签页、选中文本、文件或图像；实验性浏览器 agent（仅 Chrome 系）
- 隐私屏幕可查看/备份/清除全部本地存储数据

## 适用场景

- 在浏览器侧边栏中与本地模型对话，不依赖云端 API
- 对自己文件做本地检索问答（RAG）
- 让具备工具能力的模型读取当前标签页内容辅助浏览
- 通过 SearXNG 搭建本地隐私 web search

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: A browser side panel for chatting with local and self-hosted LLMs. Your chats, files and embeddings stay on your mac
> L24: - **Providers:** Ollama, LM Studio and llama.cpp built in; vLLM, LocalAI, KoboldCPP or any OpenAI-compatible server

## 星数曲线

```mermaid
xychart-beta
    title "Shishir435/ollama-client 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-07"]
    y-axis "stars" 67 --> 77
    line [68, 70, 72, 73, 74, 75, 76, 75, 75]
```

2026-11-07 68 → 2026-12-07 75（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7f7a654d427a` · [字段定义](../../DATASET.md)*
