# p10node/aot-llm

⭐ 20 · Rust · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/p10node/aot-llm) · 个人维护

**把量化 GGUF 模型编译成单一本地二进制的 AOT 编译器**

一个 ahead-of-time 编译器：读取量化 GGUF 模型，将其编译为一个静态原生可执行文件或带 C API 的静态/共享库（--lib）。权重嵌入二进制只读段由 OS 懒加载映射，无运行时、无模型加载，进程启动约 0.2 ms；固定 system prompt 可在编译期烘焙 KV cache，支持 --save-kv/--load-kv 跨进程续对话、--choices 输出约束、Metal GPU 路径。支持 Llama、Qwen2/2.5/3、Phi-3、Gemma 3 架构，NEON/AVX2 内核，Rust 1.98+ 从源码构建。仅支持 Apple GPU，面向单进程短回答而非批量服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GGUF 编译为单文件静态二进制或 C API 库，无运行时无加载
- 编译期烘焙 system prompt KV cache，跨进程 --save-kv/--load-kv
- NEON/AVX2/标量内核，输出与 llama.cpp 逐字节一致（贪心解码）
- 交叉编译为 musl 静态 ELF，ARM 版可在 Android adb shell 运行

## 适用场景

- 给命令行工具嵌入一个模型调用而不装运行时
- 多轮短回答的 agent 场景，进程即起即退
- 边缘/serverless/cron 任务中的单文件 LLM 部署
- 把模型以静态库链接进应用（--lib）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Ahead-of-time compiler that turns a quantized GGUF model into **one native executable**, or into **one C library** (
> L36: Compiler options (`aot-llm compile --help`): `--model PATH|hf://org/repo[:QUANT|/file.gguf]`, `--lib [static|shared
> L42: aot-llm is about **first-response latency and packaging**, not raw throughput. Same GGUF, same Apple M1 Pro, 8 thre

## 星数曲线

```mermaid
xychart-beta
    title "p10node/aot-llm 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-18 19 → 2026-12-23 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `1fcd952634c3` · [字段定义](../../DATASET.md)*
