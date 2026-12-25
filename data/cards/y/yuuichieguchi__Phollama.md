# yuuichieguchi/Phollama

⭐ 51 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yuuichieguchi/Phollama) · 个人维护

**单二进制 C++20 本地 LLM 服务器，带 Web UI 与 OpenAI/Anthropic API**

以单个 C++20 可执行文件形式提供本地大模型推理服务：llama.cpp 后端读取 GGUF、Hugging Face SafeTensors 目录与 Ollama 清单，PHOTON 后端运行 .phuf/.photon 格式模型。内置嵌入式 Web UI 与终端聊天，暴露 OpenAI/Anthropic 兼容 HTTP API，可接入编码 agent。面向本地运行模型的开发者与终端用户，提供 MoE 量化、KV 缓存、多 GPU 拆分、MCP 服务器等配置项；模型下载后可离线聊天。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制运行，Web UI 嵌入可执行文件，支持离线聊天
- 读取 GGUF、SafeTensors 与 Ollama manifest 三类模型来源
- 提供 OpenAI 兼容 API（含 /v1/images/generations）与内置 mcp-server
- 支持 MoE 量化、Radix KV 缓存、多 GPU 层拆分与推测解码

## 适用场景

- 在 Mac 或 Linux 本地起 HTTP 服务给编码 agent 接入
- 低内存设备上量化运行大参数 MoE 模型
- 浏览器或终端直接与本地模型对话

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: Phollama runs language models locally from a single C++20 executable. Chat in a browser or terminal, or connect a co
> L7: The llama.cpp backend loads GGUF files, supported Hugging Face SafeTensors directories and Ollama manifests. The PHO

## 星数曲线

```mermaid
xychart-beta
    title "yuuichieguchi/Phollama 星数(近 11 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1 --> 55
    line [5, 6, 7, 8, 12, 15, 37, 39, 42, 43, 51]
```

2026-12-09 5 → 2026-12-25 51（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d89d6b948951` · [字段定义](../../DATASET.md)*
