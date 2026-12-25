# lemonade-sdk/lemonade

⭐ 6,517 · C++ · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/lemonade-sdk/lemonade) · [官网](https://lemonade-server.ai/) · 组织维护

**本地 AI 服务器：在用户 GPU/NPU 上运行 LLM 与多模态模型**

Lemonade 提供两种形态：Lemonade Server 以本地服务形式提供与云 API 相同的接口（OpenAI、Anthropic、Ollama 兼容 API，默认端口 13305），供数百款应用接入；Embeddable Lemonade 是可打包进应用的便携二进制。支持文本生成、语音识别、TTS、图像/音频/3D 生成与文本分类，模型管理器支持 GGUF、FLM、ONNX 格式，可从 Hugging Face 与 ModelScope 拉取。提供 Windows/Linux/macOS/Docker 安装途径及 iOS/Android 移动端。由社区维护，AMD 赞助，针对 Ryzen AI、Radeon 等平台提供优化。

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

- 通过 OpenAI/Anthropic/Ollama 兼容 API 供数百款应用连接
- 支持 GGUF/FLM/ONNX 模型及 whisper、stable diffusion 等多模态模型
- 覆盖 CPU、GPU（CUDA/ROCm/Vulkan/Metal/SYL）与 XDNA2 NPU 的多后端矩阵
- 模型别名管理与主备切换（active-standby failover）

## 适用场景

- 在自己的 PC 上本地运行聊天、编程、语音与图像生成模型
- 为应用打包嵌入式的本地 AI 运行时
- 把 Claude Code、Open WebUI、Dify 等应用连接到本地模型服务
- 在本地与云服务商之间混合路由请求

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
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 6253 --> 6541
    line [6277, 6287, 6293, 6294, 6299, 6308, 6317, 6326, 6338, 6349, 6361, 6376, 6396, 6406, 6420, 6436, 6444, 6452, 6454, 6473, 6480, 6493, 6503, 6510, 6509, 6517]
```

2026-11-26 6,277 → 2026-12-25 6,517（+240）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5a5223a4d367` · [字段定义](../../DATASET.md)*
