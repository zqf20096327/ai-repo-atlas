# Llaminar/llaminar

⭐ 52 · C++ · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Llaminar/llaminar) · [官网](https://llaminar.ai) · 组织维护

**C++ 编写的 LLM 推理引擎，在 CPU/GPU/混合硬件上运行 GGUF 模型**

用 C++ 编写的 LLM 推理引擎，读取 GGUF 模型与上下文长度后由自动规划器决定硬件布局，提供 OpenAI 兼容 HTTP 服务。支持 x86-64（AVX512-VNNI/AVX2）与 ARM64 CPU、NVIDIA（CUDA）与 AMD（ROCm）GPU 及混合部署，提供张量/流水线并行、MoE expert 放置、MTP 投机解码。通过 Docker 镜像分发（alpha 阶段），发布镜像经 KLD 精度面板与基准测试认证；针对若干旗舰 GGUF 模型家族提供认证配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动规划器按硬件生成并保存部署计划，支持 TP/PP 与混合 CPU/GPU 放置
- 提供 OpenAI 兼容 HTTP 服务端，支持图像输入（--mmproj）
- 覆盖 AVX512-VNNI/AVX2/ARM64(NEON) 三类 CPU 镜像及 CUDA/ROCm GPU
- 发布镜像附 KLD 精度与吞吐基准测试证书

## 适用场景

- 在自有 CPU/GPU（含 AMD ROCm、混合 NVIDIA+AMD）服务器上本地运行 GGUF 模型
- 以 OpenAI 兼容 API 形式对外提供推理服务
- 多卡或 CPU+GPU 混合环境下对大模型做并行切分部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Llaminar runs large language models on CPUs, NVIDIA GPUs, AMD GPUs, or a mix of
> L9: Give Llaminar a GGUF model and a context size, and its auto planner chooses how
> L88: The three steps below start an OpenAI-compatible HTTP server. Run the setup

## 星数曲线

```mermaid
xychart-beta
    title "Llaminar/llaminar 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-18", "2026-12-27", "2026-12-29"]
    y-axis "stars" 47 --> 53
    line [48, 49, 50, 51, 52, 52]
```

2026-11-30 48 → 2026-12-29 52（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ca789a0bffd6` · [字段定义](../../DATASET.md)*
