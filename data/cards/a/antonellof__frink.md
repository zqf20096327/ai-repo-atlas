# antonellof/frink

⭐ 79 · Rust · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/antonellof/frink) · [官网](https://www.fratepietro.com/2026/frink-rust-alternative-to-llama-cpp/) · 个人维护

**纯 Rust 编写的 GGUF 本地推理引擎，供本地 LLM 运行**

用 Rust 从零实现的 GGUF 推理引擎，不绑定 llama.cpp 也不包装 ggml，加载器、量化内核、注意力与专家路由均为自研代码；支持稠密与 MoE 模型，后端可选 CPU、Apple Metal、CUDA（vulkan 处于早期）。提供单二进制 CLI（含 download、bench、quantize、imatrix 等子命令）、OpenAI/Anthropic/Responses 兼容服务器、结构化输出与投机解码，另有 Frink Studio Web UI 和以 frink-inference 发布的 Rust 库。基准数据公开于 benchmarks/RESULTS.md，CUDA 与 CPU 路径落后于 llama.cpp 且已列入路线图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制、无 Python，内存映射权重保持量化（K-quants、IQ、MXFP4、F16/BF16）
- OpenAI 兼容服务器，另支持 Anthropic 与 Responses API、连续批处理与 KV 复用
- MoE 支持 GPU 路由与按需流式加载专家；支持投机解码与 GBNF/JSON schema 约束输出
- frink parity 对 libllama 做逐 token/logit 一致性校验并纳入 CI

## 适用场景

- 在本机 CPU/Metal/CUDA 上运行 GGUF 量化模型
- 搭建 OpenAI 兼容的本地推理服务供客户端接入
- 对同一 GGUF 与 llama.cpp 做逐项性能与数值对比
- 作为 Rust 库嵌入自有应用做推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L25: Frink loads GGUF checkpoints and runs them on the hardware you already
> L46: - **An OpenAI-compatible server**, plus the Anthropic and Responses
> L176: Serve it on `127.0.0.1:8383` and point any OpenAI client at `/v1`.

## 星数曲线

```mermaid
xychart-beta
    title "antonellof/frink 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-05", "2026-12-13", "2026-12-14", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 70 --> 80
    line [71, 72, 73, 74, 75, 77, 78, 79, 79]
```

2026-11-28 71 → 2026-12-27 79（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `702e3b59a615` · [字段定义](../../DATASET.md)*
