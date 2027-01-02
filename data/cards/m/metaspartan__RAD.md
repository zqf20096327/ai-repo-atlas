# metaspartan/RAD

⭐ 14 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/metaspartan/RAD) · 个人维护

**面向本地 GPU/CPU 的 Rust 多模态推理引擎与服务器**

Rust 编写的原生推理引擎与服务器，零外部推理框架依赖，覆盖 LLM/VLM、图像与视频生成、3D 生成、TTS 与全双工实时语音、决策模型、LoRA 微调与基准测试。硬件后端包括 Apple Silicon (Metal+ANE)、AMD ROCm/HIP、NVIDIA CUDA、Tenstorrent Blackhole 与 AVX2/NEON CPU 回退。提供 OpenAI 兼容 API、Web UI、HuggingFace 模型下载器与 NVMe SSD 权重流式加载，通过 GitHub Releases 分发预编译二进制、.deb 包与 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模态引擎：LLM/VLM、图像/视频/3D 生成、TTS 与全双工实时语音、LoRA 微调
- 硬件后端覆盖 Apple Silicon、AMD RDNA/CDNA、NVIDIA Ampere–Blackwell、Tenstorrent Blackhole 与 CPU 回退
- 支持 GGUF、Radiance .rad、EXL3、Safetensors、MLX 等多种权重格式与 1M 上下文
- OpenAI/Anthropic 兼容 API、零依赖 Web UI、模型一键下载与 LAN Fleet 多节点路由

## 适用场景

- 在 Apple Silicon 或 AMD/NVIDIA GPU 上本地运行多模态推理服务
- 通过 OpenAI 兼容 API 接入自有应用的文本、图像、语音生成
- 低显存/纯 CPU 环境下用 SSD 流式加载运行大模型
- 做多硬件平台的推理吞吐基准测试与 LoRA 微调

## 场景标签

`推理引擎` `图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: **RAD** is a native multimodal LLM, VLM, image, video, 3D, audio (TTS, music & full-duplex realtime voice), decision
> L26: - **Hardware:** Apple Silicon **M1–M6** (Metal 3 / 4.0 / 4.1 NAX + CoreML ANE), **AMD** RDNA 3/3.5/4 & CDNA 1–4 (Li
> L32: - **Inference & Console Features:** Auto-enabled **`dStreamer`** diffusion speculative decoding (O(1) sink-preservi

## 星数曲线

```mermaid
xychart-beta
    title "metaspartan/RAD 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-22", "2027-01-02"]
    y-axis "stars" 3 --> 15
    line [4, 9, 10, 11, 12, 14, 14]
```

2026-12-04 4 → 2027-01-02 14（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `da2e154677a8` · [字段定义](../../DATASET.md)*
