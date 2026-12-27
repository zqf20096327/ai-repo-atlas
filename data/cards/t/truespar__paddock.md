# truespar/paddock

⭐ 179 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/truespar/paddock) · 组织维护

**面向 NVIDIA 与 Apple Silicon 的开源模型推理服务器**

用 Rust 编写的推理服务器，面向 NVIDIA GPU 与 Apple Silicon，提供 OpenAI 与 Anthropic 兼容 API 及内置 Studio 网页界面。README 声明其为原生引擎而非封装：调度器、分页 KV cache、内存管理与 CUDA/Metal 内核都在仓库内。包含 paddock-runner（运行模型）与 paddock（管理器）两个二进制；支持 GGUF 与 safetensors 权重及多种量化格式；面向希望在生产环境运行开源模型的组织。macOS 原生应用为预发布阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 兼容 API，含 Responses、embeddings、图像生成、音频转录、Realtime WebSocket
- 支持 GGUF 与 safetensors 权重，量化覆盖 FP8/NVFP4/MXFP4/Q8_0/Q4_K 系列及 MLX
- 内置 Studio 网页界面：下载管理模型、并排比较、提供文本/视觉/语音/OCR/分割等页面
- 内置分页 KV cache、连续批处理、radix 前缀缓存，面向 agentic 长上下文工作负载

## 适用场景

- 在生产环境用自有 GPU 部署开源模型对外提供兼容 API
- 多路并发、共享前缀的编码 agent 后端服务
- 通过 Studio 下载模型并与云端模型并排测试对比
- 本地运行视觉、语音识别、OCR、图像生成等多模态模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: AI inference server written in Rust, for NVIDIA GPUs and for Apple Silicon, with an OpenAI and
> L17: Two binaries, paddock-runner is what runs models and is really the only thing needed but we made
> L222: **APIs.** OpenAI chat completions, completions, the Responses API, embeddings,

## 星数曲线

```mermaid
xychart-beta
    title "truespar/paddock 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-27"]
    y-axis "stars" 168 --> 180
    line [169, 170, 172, 173, 174, 175, 176, 177, 178, 179, 179]
```

2026-11-28 169 → 2026-12-27 179（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9fc9e58985a8` · [字段定义](../../DATASET.md)*
