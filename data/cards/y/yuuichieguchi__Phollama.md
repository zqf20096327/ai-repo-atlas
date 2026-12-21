# yuuichieguchi/Phollama

⭐ 39 · C++ · MIT · 推送 2026-12-20 · [GitHub](https://github.com/yuuichieguchi/Phollama) · 个人维护

**单二进制本地 LLM 服务器：浏览器/终端聊天兼 API 网关**

以单个 C++20 可执行文件运行的本地推理服务器，llama.cpp 后端读取 GGUF、Hugging Face SafeTensors 目录和 Ollama manifest，PHOTON 后端运行 .phuf/.photon 格式模型。内嵌 Web UI（聊天、双模型对比 Arena、模型下载、遥测面板），提供 OpenAI/Anthropic/Ollama 兼容 API 端点供编码 agent 接入。针对内存受限场景提供 MoE 量化、Direct-I/O 权重缓存与持久化 Radix KV 缓存。支持 macOS/Windows 安装包、源码构建与 Docker。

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

- 单二进制内嵌 Web UI，可离线聊天
- 兼容 OpenAI、Anthropic、Ollama 三类客户端 API 端点
- MoE 流式量化、Direct-I/O 缓存与跨重启持久 KV 缓存
- 支持 GGUF、SafeTensors 目录与 Ollama manifest 三种模型来源

## 适用场景

- 在 Mac/本地机器上离线运行 LLM 聊天
- 为 Claude Code、Cursor 等编码 agent 提供本地 API 后端
- 32 GB 内存设备上运行大型 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Phollama runs language models locally from a single C++20 executable. Chat in a browser or terminal, or connect a co
> L93: |OpenAI-compatible clients|`/v1/chat/completions`, `/v1/responses`|
> L95: |Ollama clients|`/api/chat` and `/api/tags` with `serve --ollama-compat`|

## 星数曲线

```mermaid
xychart-beta
    title "yuuichieguchi/Phollama 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 42
    line [5, 6, 7, 8, 12, 15, 37, 39, 39]
```

2026-12-09 5 → 2026-12-21 39（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ea85bff27cb4` · [字段定义](../../DATASET.md)*
