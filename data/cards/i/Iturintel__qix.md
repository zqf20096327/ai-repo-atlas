# Iturintel/qix

⭐ 117 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Iturintel/qix) · [官网](https://iturintel.github.io/qix/) · 组织维护

**面向 GPU 服务器的自动调优 LLM 推理引擎，一条命令启动 OpenAI 兼容服务**

qix 是一个 LLM 推理服务引擎：启动时读取 GPU 与 checkpoint，自动选择并行布局、KV cache 大小、CUDA graph 与逐层 kernel（FlashInfer/FlashMLA/CUTLASS/DeepGEMM 及自有 CUDA/Triton kernel），无需手工设参。调度器、paged KV、批处理、HTTP 服务与 tokenizer 运行在 C++，Python 仅执行模型 forward。提供 OpenAI 兼容 API（流式、tool calls、结构化输出、/metrics）。要求 Linux x86_64、NVIDIA GPU（Ampere 到 Blackwell Ultra）、Python 3.10/3.12；服务器无鉴权与 TLS，需置于可信网络。状态为早期开源版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 启动时按 GPU 生成代逐层自动选择 kernel 与并行布局，--dry-run 可打印方案
- 步进循环（调度器/paged KV/批处理/HTTP 服务）以 C++ 实现
- OpenAI 兼容 HTTP API，现有客户端可直接连接，含流式、tool calls、结构化输出
- 提供基准测试脚本供用户自行测量

## 适用场景

- 在自己的 NVIDIA GPU 服务器上一条命令部署 LLM 推理服务
- 承接使用 OpenAI SDK/客户端的现有应用，无需改代码
- 对并发编码 agent 会话类负载进行吞吐压测对比

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **qix** tunes itself to your GPU, layer by layer. One command, `qix-serve`, reads your GPUs and the checkpoint,
> L17: pass. A model starts with no hand-set flags, and existing clients connect over an OpenAI-compatible
> L34: - **Existing clients work.** OpenAI chat and completions, streaming, tool calls, structured output and `/metrics`.

## 星数曲线

```mermaid
xychart-beta
    title "Iturintel/qix 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18"]
    y-axis "stars" 93 --> 119
    line [95, 101, 105, 107, 109, 111, 115, 117]
```

2026-12-03 95 → 2026-12-18 117（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `20ee271d06e8` · [字段定义](../../DATASET.md)*
