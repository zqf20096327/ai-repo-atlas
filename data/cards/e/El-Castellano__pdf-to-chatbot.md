# El-Castellano/pdf-to-chatbot

⭐ 4 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/El-Castellano/pdf-to-chatbot) · 个人维护

**本地运行的 PDF 转聊天机器人：RAG 问答并标注页码引用**

本地优先的 PDF→Markdown→RAG→聊天机器人流水线：将 PDF 逐页渲染为图像并用视觉模型转录为带页标记的 Markdown，构建嵌入索引，聊天时检索所有超过相似度阈值的片段并回答，答案带页码引用。提供 FastAPI Web UI（流式输出、波斯语 RTL、PDF 上传后台索引）与 Rich TUI 两种界面，可选语音输入输出（faster-whisper/pyttsx3）。默认通过 Ollama 运行 LFM3-Omni 与 nomic-embed-text，模型可插拔，支持任何 OpenAI 兼容 API。Web UI 无鉴权，默认仅绑定 localhost。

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

- PDF 逐页视觉转录为带页码标记的 Markdown，答案附页码引用
- "all excerpts" 检索：返回所有超阈值的片段而非仅 top-k
- Web UI 支持流式输出、波斯语 RTL、PDF 上传后台转录与索引
- Embedder/ChatModel 抽象基类，通用 HTTP 客户端支持 OpenAI 兼容端点

## 适用场景

- 把本地 PDF 书籍或文档变成可对话的知识库，回答标注页码
- 离线环境下处理波斯语 PDF 并用波斯语问答
- 通过浏览器或终端与文档内容进行语音或文字交互

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: A modular **PDF → Markdown → RAG → chatbot** pipeline running entirely on local
> L20: * **Web UI**: a polished browser chat interface (FastAPI + Tailwind) with live
> L229: ## Web UI

## 星数曲线

```mermaid
xychart-beta
    title "El-Castellano/pdf-to-chatbot 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6a6075a5211b` · [字段定义](../../DATASET.md)*
