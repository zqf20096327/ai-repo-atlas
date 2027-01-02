# oktin-labs/oktin

⭐ 141 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/oktin-labs/oktin) · [官网](https://oktin-labs.github.io/) · 组织维护

**纯 Rust 轻量无头 LLM 推理引擎，本地私有运行**

以 Rust 编写的无头 LLM 推理引擎，直接内存映射 Hugging Face SafeTensors 权重，无需 GGUF 转换、Python 或 Docker；提供 CPU SIMD 与 CUDA/ROCm/Vulkan/Metal 多后端，支持嵌入、重排、分类与 Whisper 音频转录，以 CLI、Rust SDK、8 符号 C-ABI 及本地 OpenAI/Anthropic 兼容网关（oktin-edge）暴露。默认零数据保留模式（RAM-only、本地 socket 0600、无日志）。提供 install.sh/install.ps1 安装脚本与源码编译途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接读取 HF SafeTensors，免 GGUF 转换（CPU 二进制约 1.31 MiB）
- CPU/CUDA/ROCm/Vulkan/Metal 四级后端，多模型架构（Qwen、Mixtral、Gemma、Phi、BitNet）
- 本地 OpenAI/Anthropic 兼容网关 oktin-edge，覆盖 chat/embed/rerank/audio 等路由
- 默认零数据保留（--zdr-mode strict：RAM-only、0600 socket、无日志）

## 适用场景

- 在本地或边缘设备（ARM64/笔记本 GPU）私有运行 LLM 推理
- 为应用提供 OpenAI/Anthropic 兼容的本地推理接口
- 通过 C-ABI 或 Rust SDK 将推理嵌入自有程序

## 场景标签

`推理引擎` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Ultra-lightweight pure-Rust headless AI inference engine with native GPU kernels.**
> L23: - **Embeddable everywhere:** CLI (`--json`, `--json-stream`), Rust SDK (`oktin-engine`), 8-symbol C-ABI (`oktin-ffi
> L78: ||Oktin|`llama.cpp`|`vLLM` / `SGLang`|`TensorRT-LLM`|

## 星数曲线

```mermaid
xychart-beta
    title "oktin-labs/oktin 星数(近 9 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 147
    line [3, 4, 18, 63, 89, 109, 113, 134, 134]
```

2026-12-23 3 → 2027-01-02 134（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c5fbf217a739` · [字段定义](../../DATASET.md)*
