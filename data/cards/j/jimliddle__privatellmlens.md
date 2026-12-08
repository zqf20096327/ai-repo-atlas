# jimliddle/privatellmlens

⭐ 33 · HTML · BSD-3-Clause · 推送 2026-12-03 · [GitHub](https://github.com/jimliddle/privatellmlens) · 个人维护

**零服务器单文件网页界面：本地使用 Ollama/llama.cpp 模型**

单文件浏览器界面，连接本地 Ollama 或 llama.cpp 服务器，也可运行浏览器内 WebGPU 小模型。提供流式对话、多线程管理、Markdown 渲染、语音输入，以及在浏览器内读取 PDF/DOCX/PPTX 等文档并结合 BM25 关键词与 all-MiniLM-L6-v2 语义检索回答问题并标注出处。聊天与文档在浏览器中加密存储，可选 Tavily 网页搜索、Perplexity 问答、OpenAI 图像生成（需 API key）。无应用服务器，页面直接与模型服务器通信，支持桌面与 Android/Termux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 index.html，无应用服务器，页面直接连接模型服务器
- 浏览器内读取 PDF/DOCX/PPTX 等格式，BM25+语义检索定位出处
- 本地存储加密，支持口令锁与加密备份
- 支持 Android/Termux 及 llama.cpp GPU 加速

## 适用场景

- 在本地私有环境下与 Ollama 模型对话
- 在浏览器中就 PDF/DOCX 文档提问并查看出处
- 在 Android 手机上通过 Termux 使用本地模型

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5: PrivateLLMLens is a single file browser interface for local Ollama, llama.cpp and optional in browser WebGPU models.
> L31: - Reads PDF, DOCX, PPTX, text, Markdown, log, CSV, HTML, JSON and source code files in the browser. You can attach 
> L41: - Nothing leaves your device unless you switch on a web search or cloud option for a prompt.

## 星数曲线

```mermaid
xychart-beta
    title "jimliddle/privatellmlens 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-13", "2026-12-08"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-08 32 → 2026-12-08 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `4a3fc410b18d` · [字段定义](../../DATASET.md)*
