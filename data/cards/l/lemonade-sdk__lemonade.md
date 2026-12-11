# lemonade-sdk/lemonade

⭐ 6,396 · C++ · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/lemonade-sdk/lemonade) · [官网](https://lemonade-server.ai/) · 组织维护

**给用户在自己的 GPU/NPU 上运行本地 AI 模型的服务器**

Lemonade 是一个本地 AI 服务器，提供与云 API 类似的接口能力，用户可在自己的 NPU 与 GPU 上运行用于聊天、代码、语音与图像生成的最新模型。它有两种形态：Lemonade Server 通过标准 OpenAI、Anthropic、Ollama API 连接数百个应用；Embeddable Lemonade 是可打包进自有应用的便携二进制。支持 GGUF/FLM/ONNX 格式模型，通过 Model Manager 下载，提供 lemonade CLI 进行运行、拉取、别名管理，并支持多种推理引擎后端（llamacpp、vllm、flm 等）跨 CPU/GPU/NPU。由社区维护，AMD 赞助。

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

- 通过 OpenAI/Anthropic/Ollama 标准 API 连接数百个应用
- 支持 GGUF、FLM、ONNX 模型及 whisper、stable diffusion 等多模态
- Model Manager 浏览与下载模型，可从 Hugging Face 或 ModelScope 拉取自定义模型
- 模型别名管理与主备故障切换，实验性 Cloud Offload 路由到 OpenAI 兼容云服务商

## 适用场景

- 在自己的 PC 上本地运行聊天、代码、语音、图像生成模型
- 将本地 AI 服务器接入 Open WebUI、Dify 等已有应用
- 把多模态本地 AI 能力打包进自己的应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L24: Lemonade is the local AI server that gives you the same capabilities as cloud APIs, except 100% free and private. U
> L28: * **Lemonade Server** installs a service you can connect to hundreds of great apps using standard OpenAI, Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "lemonade-sdk/lemonade 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 6173 --> 6416
    line [6193, 6209, 6212, 6218, 6228, 6241, 6244, 6250, 6259, 6264, 6267, 6269, 6277, 6287, 6293, 6294, 6299, 6308, 6317, 6326, 6338, 6349, 6361, 6376, 6396, 6396]
```

2026-11-12 6,193 → 2026-12-11 6,396（+203）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b84a64bbce39` · [字段定义](../../DATASET.md)*
