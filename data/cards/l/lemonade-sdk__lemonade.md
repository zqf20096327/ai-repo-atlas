# lemonade-sdk/lemonade

⭐ 6,493 · C++ · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/lemonade-sdk/lemonade) · [官网](https://lemonade-server.ai/) · 组织维护

**本地 AI 服务器：用 GPU/NPU 在本机运行 LLM 等多模态模型**

Lemonade 是一个本地 AI 服务器项目，提供两种形态：Lemonade Server 以服务形式安装，通过 OpenAI、Anthropic 和 Ollama 标准 API 供数百个应用连接；Embeddable Lemonade 是可打包进自研应用的便携二进制。支持文本生成、语音转写、TTS、音频与图像生成、3D 生成、文本分类，模型格式涵盖 GGUF/FLM/ONNX，可从 Hugging Face 或 ModelScope 拉取。运行于 CPU、GPU 与 XDNA2 NPU，含 AMD 工程师的 Ryzen AI/Radeon 优化后端。提供 CLI（run/pull/list/alias/backends）、Model Manager、多平台安装包与 Docker 镜像，社区维护并由 AMD 赞助。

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

- Server 暴露 OpenAI/Anthropic/Ollama 标准 API，兼容 OpenAI 客户端库（http://localhost:13305/v1）
- 支持 LLM、whisper 语音转写、stable diffusion 图像生成、TTS、3D 生成等多模态任务
- 后端覆盖 CPU、CUDA/Vulkan/ROCm/Metal/SYCL GPU 及 XDNA2 NPU，含实验性云端卸载路由
- CLI 提供模型别名管理与主备切换（lemonade alias）

## 适用场景

- 在本地 NPU/GPU 上运行聊天、编码、语音与图像生成模型
- 把便携本地 AI 能力打包进自己的应用
- 用 OpenAI 兼容客户端将本地模型接入现有工具链

## 场景标签

`推理引擎` `图像生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L24: Lemonade is the local AI server that gives you the same capabilities as cloud APIs, except 100% free and private. U
> L28: * **Lemonade Server** installs a service you can connect to hundreds of great apps using standard OpenAI, Anthropic
> L106: For hybrid setups, Lemonade can also route to any OpenAI-compatible cloud provider (Fireworks, OpenAI, OpenRouter,

## 星数曲线

```mermaid
xychart-beta
    title "lemonade-sdk/lemonade 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 6242 --> 6515
    line [6264, 6267, 6269, 6277, 6287, 6293, 6294, 6299, 6308, 6317, 6326, 6338, 6349, 6361, 6376, 6396, 6406, 6420, 6436, 6444, 6452, 6454, 6473, 6480, 6493]
```

2026-11-22 6,264 → 2026-12-21 6,493（+229）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7f1c94b6bcad` · [字段定义](../../DATASET.md)*
