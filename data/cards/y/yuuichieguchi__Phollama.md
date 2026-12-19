# yuuichieguchi/Phollama

⭐ 37 · C++ · MIT · 推送 2026-12-18 · [GitHub](https://github.com/yuuichieguchi/Phollama) · 个人维护

**单二进制本地 LLM 推理服务器，提供 Web UI 与 OpenAI/Anthropic API**

以单个 C++20 可执行文件在本地运行语言模型：llama.cpp 后端读取 GGUF、SafeTensors 目录与 Ollama manifest，PHOTON 后端运行 .phuf/.photon 格式模型。内嵌 Web UI 支持聊天、模型管理、双模型 Arena 对比、推理预算控制与遥测；终端提供 run/chat/top 命令。对外暴露 OpenAI/Anthropic/Ollama 兼容端点，可接入编码 agent。内置 MoE 量化、持久磁盘 Radix KV 缓存等内存优化。Apple Silicon 官方安装，Windows/Linux/Docker/源码构建另有说明。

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

- 单二进制内嵌 Web UI，模型就绪后可离线聊天
- 读取 GGUF、SafeTensors 目录与 Ollama manifest 三类模型格式
- 提供 OpenAI/Anthropic/Ollama 兼容端点与编码 agent 接入配置打印
- MoE 流式量化、Direct-I/O 权重缓存与跨重启持久 KV 缓存

## 适用场景

- 在 Mac/本地机器上离线运行和对话大语言模型
- 为 Claude Code、Cursor 等编码 agent 提供本地推理后端
- 在内存受限设备上通过 MoE 量化运行大参数模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Phollama runs language models locally from a single C++20 executable. Chat in a browser or terminal, or connect a co
> L7: The llama.cpp backend loads GGUF files, supported Hugging Face SafeTensors directories and Ollama manifests. The PHO
> L92: |OpenAI-compatible clients|`/v1/chat/completions`, `/v1/responses`|
> L94: |Ollama clients|`/api/chat` and `/api/tags` with `serve --ollama-compat`|

## 星数曲线

```mermaid
xychart-beta
    title "yuuichieguchi/Phollama 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 40
    line [5, 6, 7, 8, 12, 15, 37, 37]
```

2026-12-09 5 → 2026-12-19 37（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `24509da7c520` · [字段定义](../../DATASET.md)*
