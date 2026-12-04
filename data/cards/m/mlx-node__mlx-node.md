# mlx-node/mlx-node

⭐ 173 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/mlx-node/mlx-node) · [官网](https://mlx.void.app) · 个人维护

**从 Node.js 运行 MLX 模型的推理运行时与 CLI**

MLX-Node 提供在 Node.js 中运行 MLX 模型的能力，包含语言与多模态推理、HTTP 服务器、模型转换和 GRPO/SFT 训练；公开 API 为 TypeScript，原生层为 Rust/C++，运行时无需 Python。主要面向 Apple Silicon/Metal，Linux NVIDIA GB10 与 Windows ARM64 上提供实验性 CUDA 源码构建。通过 npm 安装 CLI 与 @mlx-node/lm 等包，服务器实现 /v1/responses、/v1/messages、音频转写与合成等端点，支持连续批处理与分页 KV cache。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Node.js/TypeScript API 的 MLX 推理，含流式输出、工具调用与 KV cache 管理
- 内置 HTTP 服务器，实现 /v1/responses、/v1/messages、rerank 与音频转写/合成端点
- GRPO 与 SFT 训练器，支持自定义奖励、梯度累积与断点续训
- 本地编码 agent（mlx agent / mlx launch claude）

## 适用场景

- 在 Node.js 应用中本地运行 LLM、VLM、ASR、TTS 与重排模型
- 部署兼容 /v1/responses 与 /v1/messages 协议的本地推理服务
- 在 Apple Silicon 上用 TypeScript 做 GRPO/SFT 微调

## 场景标签

`推理引擎` `语音识别` `语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L8: MLX-Node runs MLX models from Node.js. It includes language and multimodal inference, an HTTP server, model conversi
> L10: The main target is Apple Silicon with Metal. CUDA source builds are available for Linux on NVIDIA DGX Spark and Win

## 星数曲线

```mermaid
xychart-beta
    title "mlx-node/mlx-node 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-13", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04"]
    y-axis "stars" 165 --> 174
    line [166, 167, 168, 170, 171, 173, 173]
```

2026-11-01 166 → 2026-12-04 173（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `99cc5f803722` · [字段定义](../../DATASET.md)*
