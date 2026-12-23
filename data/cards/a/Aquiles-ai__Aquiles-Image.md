# Aquiles-ai/Aquiles-Image

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Aquiles-ai/Aquiles-Image) · [官网](https://aquiles-ai.vercel.app) · 组织维护

**自托管扩散模型推理服务器：兼容 OpenAI 客户端生成图像/视频**

基于 FastAPI 与 Diffusers 的推理服务器，在自有硬件上运行图像与视频生成模型，提供 OpenAI 兼容 API（/images/generations、/images/edits、/videos），无需改代码即可从外部图像 API 切换到自托管。支持按共享参数自动分批、多 GPU 分布式推理与负载均衡（图像模型）、LoRA 与 GGUF 量化模型加载，内置基准测试与图像清理命令。通过 PyPI 或 Docker 部署，多数模型需 24GB+ 显存，视频模型要求 H100/A100-80GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API，官方客户端零代码改动接入
- 30+ 原生模型 + AutoPipeline 运行任意 Diffusers 架构（仅 T2I）
- 多 GPU 分布式推理与动态负载均衡（图像模型）
- LoRA 加载与 GGUF 量化支持，内置吞吐/延迟基准测试

## 适用场景

- 把图像生成从外部 API 迁到自有服务器以控制数据与成本
- 为应用提供自托管的 OpenAI 格式图像生成接口
- 在多 GPU 环境下水平扩展图像推理吞吐
- 用 FLUX/Qwen/Wan 等模型做文生图、图生图与文生视频

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L20: **Aquiles-Image** is a production-ready API server that lets you run state-of-the-art image and video generation mo
> L36: - **🔌 OpenAI Compatible** - Use the official OpenAI client with zero code changes
> L251: (CUDA 13.0), one for image models and one for video models. Prebuilt images are published

## 星数曲线

```mermaid
xychart-beta
    title "Aquiles-ai/Aquiles-Image 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-24 28 → 2026-12-23 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7d55f961bb31` · [字段定义](../../DATASET.md)*
