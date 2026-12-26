# surya-koritala/Glyd

⭐ 182 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/surya-koritala/Glyd) · [官网](https://surya-koritala.github.io/Glyd/guide/) · 个人维护

**为开发者提供带无损压缩的开放 LLM 推理引擎**

用 Rust 编写、内置 CUDA kernel 的开源大模型推理引擎：对模型权重做无损或有损压缩，按本机 GPU、内存和磁盘规划模型分布并运行，提供 OpenAI、Anthropic、Ollama 兼容 API。支持从笔记本 GPU 到多卡、多机（glyd cluster）部署，支持 GGUF、AWQ、GPTQ 等格式检查点。Linux 安装脚本一键安装，Windows 为 preview；CPU 后端可运行但速度慢。除推理引擎外还附带独立的文件压缩工具。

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

- 5 个压缩等级，penguin 级无损（约 10.8 bits/weight），planner 自动选择适配等级
- OpenAI/Anthropic/Ollama 兼容 API 与结构化输出、强制工具调用
- 支持多 GPU 单机与多机集群（glyd cluster，实验性）
- 按模型家族支持（Gemma/Qwen/Llama 等 40+ 家族），读取 GGUF/AWQ/GPTQ/MLX 等格式

## 适用场景

- 在笔记本 GPU 上以压缩等级运行大模型
- 为工具链提供 OpenAI 兼容的本地推理 API
- 把 MoE 模型分布到多卡、RAM 和 NVMe 上运行

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: Glyd is an open-source inference engine for large language models, written in Rust with its own CUDA kernels. It
> L22: and disk you have, and serves it with OpenAI-, Anthropic- and Ollama-compatible APIs. One program, no Python.

## 星数曲线

```mermaid
xychart-beta
    title "surya-koritala/Glyd 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 181 --> 188
    line [186, 187, 186, 187, 186, 185, 184, 183, 182, 183, 182, 182]
```

2026-11-27 186 → 2026-12-26 182（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `54b18f7753bd` · [字段定义](../../DATASET.md)*
