# yuuichieguchi/Phollama

⭐ 39 · C++ · MIT · 推送 2026-12-20 · [GitHub](https://github.com/yuuichieguchi/Phollama) · 个人维护

**单二进制本地 LLM 服务器：跑 GGUF/SafeTensors/Ollama 模型并提供 OpenAI/Anthropic API**

以单个 C++20 可执行文件形式运行的本地模型服务器，内嵌 Web UI，通过 llama.cpp 后端加载 GGUF、SafeTensors 目录与 Ollama 清单，PHOTON 后端运行 .phuf/.photon 格式模型。提供聊天界面、模型下载管理、双模型对比 Arena、终端 TUI 与 `Phollama top` 监控，暴露 OpenAI、Anthropic、Ollama 兼容端点供编码代理接入。面向需要在内存受限设备上本地运行大模型的开发者，内置 MoE 量化、Direct-I/O 权重缓存与跨重启持久化 Radix KV 缓存等内存控制机制；部分功能（--moe-cache-aware、外部存储方案）标注为实验性。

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

- 单二进制内嵌 Web UI，下载模型后可离线使用
- llama.cpp 后端读取 GGUF、Hugging Face SafeTensors 目录与 Ollama 清单
- 提供 OpenAI/Anthropic/Ollama 兼容端点并输出 Claude Code、Cursor 等客户端配置
- MoE 流式量化、Direct-I/O 权重缓存与跨重启持久 KV 缓存

## 适用场景

- 在没有 GPU 的 Mac 上用有限内存跑大 MoE 模型
- 给 Claude Code/Cursor 等编码代理接一个本地推理端点
- 浏览器或终端里与本地模型聊天并对比两个模型的表现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Phollama runs language models locally from a single C++20 executable. Chat in a browser or terminal, or connect a co
> L107: |OpenAI-compatible clients|`/v1/chat/completions`, `/v1/responses`|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `177753105cc3` · [字段定义](../../DATASET.md)*
