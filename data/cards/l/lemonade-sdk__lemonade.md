# lemonade-sdk/lemonade

⭐ 6,473 · C++ · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/lemonade-sdk/lemonade) · [官网](https://lemonade-server.ai/) · 组织维护

**在本地 NPU/GPU 上运行 LLM 的 AI 服务器**

Lemonade 提供两种形态：Lemonade Server 以标准 OpenAI/Anthropic/Ollama API 服务本地模型，可接入数百个应用；Embeddable Lemonade 是可打包进自有应用的便携二进制。支持文本生成、语音识别、TTS、图像/音频/3D 生成等多种模态，覆盖 CPU、GPU、NPU 设备与 llamacpp、vllm、flm 等引擎，内置 Model Manager 下载 GGUF/FLM/ONNX 模型。由社区维护并获 AMD 赞助，Windows/Linux/macOS 及 Docker 提供安装。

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

- 以 OpenAI、Anthropic、Ollama 兼容 API 服务本地模型
- 多模态支持：文本生成、语音识别/TTS、图像、音频、3D 生成
- 支持 GGUF/FLM/ONNX 格式，可从 Hugging Face 或 ModelScope 拉取模型
- 模型别名管理与主备故障切换；可路由到云端 OpenAI 兼容提供商

## 适用场景

- 在自有 PC 的 NPU/GPU 上运行本地模型进行对话、编码、生图
- 把本地 AI 服务接入 Open WebUI、Dify 等现有应用
- 将 Embeddable Lemonade 打包进自己的应用提供本地 AI 能力
- 本地与云端模型混合路由（Cloud Offload）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L24: Lemonade is the local AI server that gives you the same capabilities as cloud APIs, except 100% free and private. U
> L28: * **Lemonade Server** installs a service you can connect to hundreds of great apps using standard OpenAI, Anthropic
> L120: Lemonade supports multiple inference engines for LLM, speech, TTS, and image generation, and each has its own back

## 星数曲线

```mermaid
xychart-beta
    title "lemonade-sdk/lemonade 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 6228 --> 6495
    line [6250, 6259, 6264, 6267, 6269, 6277, 6287, 6293, 6294, 6299, 6308, 6317, 6326, 6338, 6349, 6361, 6376, 6396, 6406, 6420, 6436, 6444, 6452, 6454, 6473, 6473]
```

2026-11-20 6,250 → 2026-12-19 6,473（+223）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `d252093f29a7` · [字段定义](../../DATASET.md)*
