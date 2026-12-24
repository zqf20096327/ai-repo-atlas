# jasonacox/TinyLLM

⭐ 358 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jasonacox/TinyLLM) · 个人维护

**在消费级硬件上搭建本地 LLM 与聊天机器人网页界面**

该项目指导用户在消费级硬件上部署本地 LLM 推理服务，并提供类 ChatGPT 的聊天网页界面。核心机制：通过 Ollama、llama.cpp 或 vLLM 三种推理服务器建立 OpenAI 兼容 API，聊天端为 FastAPI 应用，支持多会话、对话历史、URL/PDF 摘要、新闻/股票/天气查询及向量数据库 RAG。限制：Ollama 与 llama-cpp-python 服务器单次仅处理一个会话；vLLM 需较大显存的 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Ollama/llama.cpp/vLLM 三种后端提供 OpenAI 兼容 API
- 聊天界面支持 URL/PDF 摘要、新闻、股票、天气与向量库 RAG
- 给出 llama-cpp-python（GGUF 量化）与 vLLM 的推荐模型清单
- 提供 Ollama 模型常驻内存的环境变量配置方法

## 适用场景

- 在没有云端 API 的机器上本地运行 LLM 并通过网页对话
- 用消费级 GPU 搭建 OpenAI 兼容的本地推理服务
- 给本地 LLM 接入网页摘要、新闻和向量库检索能力

## 场景标签

`聊天机器人` `RAG` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L5: This project helps you build a small locally hosted LLM with a ChatGPT-like web interface using consumer grade hardw
> L12: * Builds a local OpenAI API web service via Ollama, llama.cpp or vLLM.
> L38: To run a local LLM, you will need an inference server for the model. This project recommends these options: vLLM, l

## 星数曲线

```mermaid
xychart-beta
    title "jasonacox/TinyLLM 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-04", "2026-12-23", "2026-12-24"]
    y-axis "stars" 356 --> 360
    line [357, 358, 359, 358, 358]
```

2026-11-25 357 → 2026-12-24 358（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5808a0e6da54` · [字段定义](../../DATASET.md)*
