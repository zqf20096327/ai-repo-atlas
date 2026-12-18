# surya-koritala/Glyd

⭐ 184 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/surya-koritala/Glyd) · [官网](https://surya-koritala.github.io/Glyd/guide/) · 个人维护

**本地/多卡服务器上跑开源 LLM 的 Rust 推理引擎，带无损压缩**

用 Rust 编写、自带 CUDA kernel 的开源 LLM 推理引擎：对模型权重做无损或可选有损压缩，按本机 GPU/RAM/磁盘规划模型放置，并以 OpenAI、Anthropic、Ollama 兼容 API 提供服务。单二进制程序、无 Python 依赖。支持 30 余个模型家族（按 config.json 识别家族，任意尺寸/微调可用），可从 GGUF 及 AWQ/GPTQ 等多种量化 checkpoint 加载。Linux x86_64/aarch64 走安装脚本，Windows 为预览版；CPU 后端可用但速度慢。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- penguin 级无损压缩（约 10.8 bits/weight，逐位保持原权重）
- 单程序提供 OpenAI/Anthropic/Ollama 三种兼容 API，无 Python 依赖
- planner 按本机 GPU/RAM/磁盘自动选择压缩级别并分配模型部件
- 多 GPU 分层、多机 Starlings 集群（Beta），另附独立文件无损压缩器

## 适用场景

- 在笔记本 GPU 上以压缩级别跑进超出显存的开源模型
- 为 LangChain/Continue/Claude Code 等工具提供本地 OpenAI 兼容 API
- 多 GPU 服务器上切分部署大参数 MoE 模型（专家放 RAM/NVMe）

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: Glyd is an open-source inference engine for large language models, written in Rust with its own CUDA kernels. It
> L22: and disk you have, and serves it with OpenAI-, Anthropic- and Ollama-compatible APIs. One program, no Python.
> L139: |APIs|OpenAI (Chat Completions, Responses), Anthropic Messages, Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "surya-koritala/Glyd 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 183 --> 201
    line [200, 190, 187, 186, 187, 186, 187, 186, 185, 184, 184]
```

2026-11-19 200 → 2026-12-18 184（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `b856c940e4a4` · [字段定义](../../DATASET.md)*
