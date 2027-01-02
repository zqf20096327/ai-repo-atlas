# Ulmium/ulmium

⭐ 11 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Ulmium/ulmium) · [官网](https://pypi.org/project/ulmium/) · 个人维护

**面向开发者的 Apple 芯片本地 LLM 推理引擎**

在 Mac（Apple silicon）上运行语言模型的推理引擎，手写 Metal 内核，不依赖 MLX、PyTorch 或 llama.cpp。提供 OpenAI 兼容服务器（chat/completions、completions、embeddings，支持流式、tool calls、JSON schema 约束输出）、Python API、投机解码（draft model）、图像与带声音视频生成。加载 4/8-bit MLX 格式检查点，使用 paged KV cache。要求 macOS 14+、Python 3.11+；最快的内核依赖 M5 起的神经加速器并需 macOS 26.4+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容服务器与 Python API，支持 tool calls、流式与 JSON schema 输出
- 投机解码（含专属 draft 模型）加速单请求生成
- 支持文本、嵌入、图像（FLUX.2 klein、Z-Image-Turbo）与带声音视频（LTX-2.3）
- 手写 Metal 内核、paged KV cache、8-bit prompt 计算

## 适用场景

- 在 Mac 上本地运行 Qwen/Gemma/Llama 等模型并通过 OpenAI 客户端调用
- 为本地应用批量并发提供 LLM 服务
- 生成 JSON 结构化输出或工具调用
- 本地生成图像与视频

## 场景标签

`推理引擎` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: Ulmium runs language models on your Mac and serves many requests at once, as vLLM and SGLang
> L11: videos. Everything from the matrix kernels to the scheduler is written for Apple GPUs, without
> L84: The server speaks the OpenAI API at `/v1/chat/completions`, `/v1/completions` and

## 星数曲线

```mermaid
xychart-beta
    title "Ulmium/ulmium 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 11
    line [5, 7, 10, 10]
```

2026-12-30 5 → 2027-01-02 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `610348d0ff03` · [字段定义](../../DATASET.md)*
