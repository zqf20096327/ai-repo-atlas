# wjsghk7664/CUDAXceed

⭐ 15 · Cuda · MIT · 推送 2027-01-01 · [GitHub](https://github.com/wjsghk7664/CUDAXceed) · [官网](https://wjsghk7664.github.io/CUDAXceed/) · 个人维护

**面向多代 NVIDIA GPU 的 C++20/CUDA LLM/VLM 推理引擎**

以 C++20/CUDA 编写的 LLM 与 VLM 推理引擎，统一编译 Volta、Turing、Ampere、Ada、Blackwell 五代架构及 Pascal portable 包于单一 fat binary，运行时按 GPU 分派。提供 vx 命令行套件（inspect/plan/chat/serve/benchmark），支持 MoE 与 Dense/VLM 模型、GGUF 与多种自研量化格式、推测解码，并以 OpenAI/Anthropic/Responses/Ollama 协议对外服务。需自行用 CMake 编译，亦提供 Docker 镜像；不依赖 Python 运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一二进制内含 5 代 NVIDIA 架构专用包并运行时按 GPU 分派
- vx 套件提供拉取、推理、HTTP 服务与基准测试
- 3 层 VRAM↔RAM↔NVMe offload 与多种量化编解码（VTQ/FITQ/NVFP4 等）
- 零外部运行时框架、零 Python 依赖，Docker 镜像可用

## 适用场景

- 在 V100 到 RTX 50 等不同代 NVIDIA GPU 上运行 GGUF 格式 LLM
- 以 OpenAI 兼容 HTTP 接口对外提供模型推理服务
- 针对特定 GPU 架构导出精简的 Dense/VLM 专用分支构建

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14:  The unified C++20/CUDA upstream inference engine for the entire Xceed ecosystem — natively specialized across all 
> L26: **CUDAXceed v1.0.1** is the canonical upstream Single Source of Truth (SSOT) from which all **10** specialized **`*
> L35: - **Zero External Runtime Frameworks & Dedicated Quantization Codecs**:

## 星数曲线

```mermaid
xychart-beta
    title "wjsghk7664/CUDAXceed 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 15
    line [7, 8, 12, 13, 14, 14]
```

2026-12-27 7 → 2027-01-02 14（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `32c104a02dfb` · [字段定义](../../DATASET.md)*
