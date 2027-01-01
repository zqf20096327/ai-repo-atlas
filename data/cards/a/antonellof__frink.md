# antonellof/frink

⭐ 81 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/antonellof/frink) · [官网](https://www.fratepietro.com/frink/) · 个人维护

**纯 Rust 的 GGUF 推理引擎，本地运行大模型并兼容 OpenAI API**

Frink 用纯 Rust 实现加载器、内核、注意力与专家路由，从命令行或 OpenAI 兼容服务器运行 GGUF 模型，无 C/C++ 引擎底层。支持 120 种模型架构（稠密与 MoE）、K-quants/IQ/MXFP4 等量化格式，权重内存映射并保持量化。服务器提供 OpenAI/Anthropic/Responses API、工具调用、JSON schema、GBNF 输出、嵌入、重排与图像输入，含连续批处理与前缀共享。提供推测解码、量化/切分/基准等工具，并可作为 Rust 库（frink-inference）嵌入。安装脚本目前只覆盖 macOS arm64 与 Linux x86_64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 实现，无 C/C++ 引擎底层，命令与 llama.cpp 一致
- 120 种架构支持 logit 对比验证，稠密与 MoE
- 服务器提供 OpenAI/Anthropic/Responses API 与工具调用、结构化输出
- 推测解码：draft 模型、MTP 头或无第二模型的 n-gram 草稿

## 适用场景

- 在本地 CPU/Metal/CUDA 机器上运行 GGUF 模型推理
- 起一个 OpenAI 兼容的本地推理服务器供编码 agent 接入
- 对模型做量化、imatrix、切分与基准测试
- 在 Rust 程序中嵌入流式文本生成能力

## 场景标签

`推理引擎` `模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **A GGUF inference engine in pure Rust, for CPU, Apple Metal and CUDA.**
> L21: Frink runs GGUF language models from the command line or behind an

## 星数曲线

```mermaid
xychart-beta
    title "antonellof/frink 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-13", "2026-12-14", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-28", "2027-01-01"]
    y-axis "stars" 71 --> 82
    line [72, 73, 74, 75, 77, 78, 79, 80, 81]
```

2026-12-03 72 → 2027-01-01 81（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bbc964a75433` · [字段定义](../../DATASET.md)*
