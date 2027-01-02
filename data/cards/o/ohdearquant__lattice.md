# ohdearquant/lattice

⭐ 48 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ohdearquant/lattice) · [官网](https://khive.ai) · 个人维护

**纯 Rust 本地推理引擎：在本机运行 transformer 模型做生成与嵌入**

用 Rust 从零实现的 transformer 推理引擎，在本机运行模型完成聊天、文本嵌入、重排序、文档 OCR 与时间序列预测；权重加载、tokenizer、前向传播、量化与 LoRA 训练均为 Rust 实现，不依赖 ONNX、Python 或外部 ML 运行时。Apple Silicon 上使用 Metal，CPU 路径用 AVX2/NEON SIMD。提供 HTTP 服务器（chat completions、Anthropic 风格 messages、embeddings 路由）、`lattice` 命令行工具与可独立使用的 crate 工作区，另附原生 macOS 应用 Lattice Studio。构建需 Rust 1.93+，支持预编译二进制与树莓派。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- chat/embeddings/rerank/OCR/预测五类任务同一引擎，支持 Qwen、Gemma、BGE、E5、PaddleOCR-VL、Chronos-2 等模型
- 纯 Rust 实现：含手写 Metal shader、SIMD kernel、4-bit 量化（QuaRot）与 LoRA 训练
- HTTP 服务器提供 chat completions、Anthropic 风格 messages、embeddings 与 LoRA 路由，支持流式输出
- JSON Schema/GBNF 约束解码、Sinkhorn 最优传输求解器、Lattice Studio 桌面应用

## 适用场景

- 在 Mac/Linux 本机起一个 OpenAI 兼容端点跑本地模型
- 离线生成多语言文本嵌入用于索引与检索
- 本地做图像 OCR 与时间序列分位数预测
- 训练并按请求切换 LoRA 适配器而无需重载模型

## 场景标签

`推理引擎` `微调` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: A pure Rust engine that runs transformer models on your own machine: chat, embeddings,
> L14: No ONNX, no Python, no CUDA and no external ML runtime. Weight loading, tokenizers, the forward
> L103: - **HTTP server.** Chat completions, Anthropic-style messages, embeddings, model list and LoRA

## 星数曲线

```mermaid
xychart-beta
    title "ohdearquant/lattice 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-06", "2027-01-01", "2027-01-02"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-12-04 46 → 2027-01-02 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `fb59e3800455` · [字段定义](../../DATASET.md)*
