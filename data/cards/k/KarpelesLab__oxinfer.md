# KarpelesLab/oxinfer

⭐ 24 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/KarpelesLab/oxinfer) · [官网](https://karpeleslab.github.io/oxinfer/) · 组织维护

**纯 Rust 本地推理运行时：跑语言/视觉/语音/嵌入模型**

以纯 Rust 实现的本地推理运行时，直接从 safetensors/GGUF/MLX 权重文件读取并自行实现矩阵乘、注意力、RoPE 等运算，不依赖 BLAS 或 ML 框架；支持 CPU SIMD 路径与 Metal/CUDA/Vulkan/WebGPU 运行时检测，并提供浏览器 WebAssembly 构建。内置 `oxinfer web` 浏览器界面（模型目录、下载、聊天、生图、转录、TTS），同时暴露 OpenAI 兼容与 Anthropic 兼容 API。当前版本为 0.0.x，API 与文件格式可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 无 BLAS、无 ML 框架，权重直接读自 safetensors/GGUF/MLX 并手写 SIMD 内核
- 支持 Metal/CUDA/Vulkan/WebGPU 运行时检测，构建期无需链接 GPU 库
- 提供 OpenAI 兼容与 Anthropic 兼容 API 及浏览器内 WebGPU 运行
- 超大模型可从存储流式读取权重（无主节点集群、模型切分）

## 适用场景

- 在没有 GPU 的机器或浏览器标签页中运行语言模型
- 为 opencode/Claude Code/Aider 等应用提供本地 OpenAI 兼容接口
- 本地执行文生图、语音转文字、文本转语音与嵌入计算
- 以 Rust/C API 将推理嵌入自有程序

## 场景标签

`推理引擎` `图像生成` `语音合成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L8: Local inference in pure Rust for language, vision, image, speech and embedding models: run
> L34: The same address serves an OpenAI-compatible API (`/v1`) and Anthropic's (`/v1/messages`). The
> L61: Supported models. No BLAS, no ML framework: weights are read straight out of

## 星数曲线

```mermaid
xychart-beta
    title "KarpelesLab/oxinfer 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-20", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1 --> 26
    line [3, 4, 5, 6, 7, 10, 19, 22, 24, 24]
```

2026-11-26 3 → 2027-01-02 24（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `259df13fc09f` · [字段定义](../../DATASET.md)*
