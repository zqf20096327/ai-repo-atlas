# jasonacox/TinyLLM

⭐ 358 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jasonacox/TinyLLM) · 个人维护

**在消费级硬件上搭建本地 LLM 与 Chatbot 网页界面**

TinyLLM 提供一套搭建本地大语言模型服务与类 ChatGPT 网页聊天界面的配置与脚本。推理服务端可选 Ollama、llama-cpp-python 或 vLLM 三种方案，均通过 OpenAI 兼容 API 接入，并用 TinyLLM Router 统一多服务端地址与故障切换。聊天应用基于 FastAPI，支持多会话历史、URL/PDF 摘要、新闻、股票、天气查询及向量数据库 RAG。README 给出硬件要求（8GB+ 内存、GPU 或 Apple M1/M2）、Docker 快速启动与手动安装步骤，并列出适配各服务端的推荐模型清单。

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

- 支持 Ollama、llama-cpp-python、vLLM 三种 OpenAI 兼容推理服务端
- TinyLLM Router 为多 LLM 服务端提供统一地址与故障切换
- 聊天界面支持 URL/PDF 摘要、新闻、股票、天气与向量库 RAG
- Ollama 模型常驻配置（KEEP_ALIVE/最大加载数/上下文上限）

## 适用场景

- 用消费级显卡或 Apple Silicon 在本地跑大模型聊天服务
- 为家庭/小型环境搭建类 ChatGPT 的私有网页聊天界面
- 在本地模型上叠加网页摘要、新闻、行情等 RAG 查询

## 场景标签

`聊天机器人` `RAG` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L12: * Builds a local OpenAI API web service via Ollama, llama.cpp or vLLM.
> L49: To run a local LLM, you will need an inference server for the model. This project recommends these options: vLLM, l
> L126: The TinyLLM Chatbot is a simple web based python FastAPI app that allows you to chat with an LLM using the OpenAI 

## 星数曲线

```mermaid
xychart-beta
    title "jasonacox/TinyLLM 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-23", "2027-01-01"]
    y-axis "stars" 357 --> 360
    line [358, 359, 358, 358]
```

2026-12-03 358 → 2027-01-01 358（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8233015e8e45` · [字段定义](../../DATASET.md)*
