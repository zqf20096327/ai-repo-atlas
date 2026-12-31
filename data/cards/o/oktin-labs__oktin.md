# oktin-labs/oktin

⭐ 113 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/oktin-labs/oktin) · [官网](https://oktin-labs.github.io/) · 组织维护

**纯 Rust 无头 LLM 推理引擎，带原生 GPU 内核与本地网关**

以 Rust 编写的无头推理引擎，直接内存映射 Hugging Face SafeTensors 检查点，无需 GGUF 转换、Python 或 Docker；二进制体积 0.48–1.60 MiB，默认零数据保留模式（RAM-only、本地 socket 权限 0700/0600、不写日志）。支持嵌入/重排/分类、MoE、线性注意力等架构与量化 KV；通过 CLI、Rust SDK、8 符号 C-ABI 与 oktin-edge 网关（OpenAI/Anthropic 路由）嵌入使用。ROCm/Vulkan/Metal 后端标注为待硬件回执验证。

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

- 直接读取 SafeTensors，零格式转换、零 Python、零 Docker
- 提供 CLI、Rust SDK、C-ABI 与 OpenAI/Anthropic 兼容网关（oktin-edge）四种嵌入方式
- 默认严格零数据保留模式：RAM-only、0700/0600 socket、无日志
- CPU/CUDA 已硬件验证，ROCm/Vulkan/Metal 后端处于待回执状态

## 适用场景

- 在本地或边缘设备上运行 Hugging Face 格式的 LLM
- 通过本地网关为应用提供 OpenAI/Anthropic 风格的推理接口
- 在隐私敏感环境中部署零数据保留的推理服务
- 将推理能力以 C-ABI 或 Rust SDK 形式嵌入其他软件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: Oktin — Headless LLM Inference Engine in Rust with Native GPU Kernels
> L22: - **Embeddable everywhere:** CLI (`--json`, `--json-stream`), Rust SDK (`oktin-engine`), 8-symbol C-ABI (`oktin-ffi
> L72: ||Oktin|`llama.cpp`|`vLLM` / `SGLang`|`TensorRT-LLM`|

## 星数曲线

```mermaid
xychart-beta
    title "oktin-labs/oktin 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 124
    line [3, 4, 18, 63, 89, 109, 113]
```

2026-12-23 3 → 2026-12-31 113（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `396987bdeb6f` · [字段定义](../../DATASET.md)*
