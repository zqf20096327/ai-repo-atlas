# lemonade-sdk/lemonade

⭐ 6,376 · C++ · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/lemonade-sdk/lemonade) · [官网](https://lemonade-server.ai/) · 组织维护

**本地 AI 服务器：在用户自己的 NPU/GPU 上运行 LLM 等多模态模型**

Lemonade 提供两种形态：Lemonade Server 以 OpenAI、Anthropic、Ollama 兼容 API 暴露本地模型，可接入数百款应用；Embeddable Lemonade 是可打包进自有应用的可移植二进制。支持文本生成、语音识别、TTS、音频/图像/3D 生成与文本分类，模型格式覆盖 GGUF/FLM/ONNX，可从 Hugging Face 或 ModelScope 拉取。提供 Model Manager、模型别名与主备切换、Cloud Offload 路由到 OpenAI 兼容云提供商（实验性）。由社区维护，AMD 赞助，针对 Ryzen AI、Radeon 等硬件优化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过标准 OpenAI/Anthropic/Ollama API 服务本地模型（端口 http://localhost:13305/v1）
- 支持多模态：文本生成、whisper 语音识别、TTS、图像/音频/3D 生成、文本分类
- 多后端多硬件支持：CPU/GPU/NPU，含 CUDA、ROCm、Vulkan、Metal 与 XDNA2 NPU
- CLI 提供模型列表/下载/运行与别名主备故障切换

## 适用场景

- 在自己的 PC 上私密运行聊天、编码、语音与图像生成模型
- 把本地 AI 能力通过 OpenAI 兼容 API 接入 Open WebUI、Dify 等应用
- 将 Embeddable Lemonade 打包进自有应用提供本地多模态推理
- 混合部署：本地模型搭配云端 OpenAI 兼容提供商路由

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L24: Lemonade is the local AI server that gives you the same capabilities as cloud APIs, except 100% free and private. U
> L28: * **Lemonade Server** installs a service you can connect to hundreds of great apps using standard OpenAI, Anthropic
> L112: Lemonade supports a wide variety of LLMs (**GGUF**, **FLM**, and **ONNX**), whisper, stable diffusion, etc. models

## 星数曲线

```mermaid
xychart-beta
    title "lemonade-sdk/lemonade 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 6123 --> 6382
    line [6144, 6176, 6184, 6193, 6209, 6212, 6218, 6228, 6241, 6244, 6250, 6259, 6264, 6267, 6269, 6277, 6287, 6293, 6294, 6299, 6308, 6317, 6326, 6338, 6349, 6361, 6361]
```

2026-11-08 6,144 → 2026-12-08 6,361（+217）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `530104dac4c0` · [字段定义](../../DATASET.md)*
