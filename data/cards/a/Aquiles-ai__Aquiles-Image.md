# Aquiles-ai/Aquiles-Image

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Aquiles-ai/Aquiles-Image) · [官网](https://aquiles-ai.vercel.app) · 组织维护

**自托管扩散模型推理服务器：兼容 OpenAI 客户端生成图像/视频**

基于 FastAPI 与 Diffusers 的 API 服务器，在自有基础设施上运行图像与视频生成模型，暴露 OpenAI 兼容端点（/images/generations、/images/edits、/videos），官方 OpenAI 客户端可直接接入。原生支持 30+ 模型，含 FLUX、SD3.5、Qwen-Image、Wan2.x、HunyuanVideo、LTX-2、MiniMax-H3 等；不在原生清单的 Diffusers 架构可经 AutoPipeline 部署。提供多 GPU 分布式推理、请求批处理、LoRA 与 GGUF 量化加载、内置基准测试、生成图像定时清理，PyPI 安装并提供 CUDA 13.0 的 Docker 镜像。多数模型要求 24GB+ VRAM，视频模型要求 H100/A100-80GB。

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
- 原生支持 30+ 图像/视频生成模型，另有 AutoPipeline 扩展任意 Diffusers 架构
- 多 GPU 分布式推理与按共享参数的请求智能批处理
- LoRA 与 GGUF 量化加载，内置基准测试与图像清理 CLI

## 适用场景

- 把外部图像生成 API 迁移到自有服务器自托管
- 为应用提供图像生成/图像编辑后端服务
- 多 GPU 环境下部署高吞吐视频生成服务

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L20: **Aquiles-Image** is a production-ready API server that lets you run state-of-the-art image and video generation mo
> L36: - **🔌 OpenAI Compatible** - Use the official OpenAI client with zero code changes

## 星数曲线

```mermaid
xychart-beta
    title "Aquiles-ai/Aquiles-Image 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-03 28 → 2027-01-02 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `09965a912d0e` · [字段定义](../../DATASET.md)*
