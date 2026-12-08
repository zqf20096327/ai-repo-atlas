# lemonade-sdk/lemonade

⭐ 6,361 · C++ · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/lemonade-sdk/lemonade) · [官网](https://lemonade-server.ai/) · 组织维护

**本地 AI 服务器：在自有 GPU/NPU 上运行多模态本地模型**

Lemonade 提供两种形态：Lemonade Server 以服务形式安装，通过标准 OpenAI、Anthropic、Ollama API 供数百个应用连接；Embeddable Lemonade 为可打包进自有应用的二进制。支持文本生成、语音识别、TTS、图像/音频/3D 生成，模型格式覆盖 GGUF、FLM、ONNX，可从 Hugging Face 或 ModelScope 拉取，内置 Model Manager 与 CLI（run/pull/alias/backends）。提供 Windows/Linux/macOS/Docker/源码多种安装途径，由 AMD 赞助并针对 Ryzen AI、Radeon 等平台提供优化。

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

- 以 OpenAI/Anthropic/Ollama 标准 API 暴露本地模型（端口 http://localhost:13305/v1）
- 支持 CPU、GPU（Vulkan/CUDA/ROCm/Metal）与 XDNA2 NPU 多后端推理引擎
- 多模态：文本、whisper 语音识别、TTS、图像、音频与 3D 生成
- 模型别名管理与 active-standby 故障切换；实验性 Cloud Offload 可路由到云端 OpenAI 兼容服务商

## 适用场景

- 在自己的 PC 上私有免费地跑聊天、编程、语音与图像生成模型
- 把本地模型接入 Open WebUI、Dify、AnythingLLM 等现有应用
- 打包 Embeddable Lemonade 为自有应用提供本地 AI 能力
- 在 AMD NPU/GPU 平台上获得针对 Ryzen AI 的优化推理

## 场景标签

`推理引擎` `图像生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L24: Lemonade is the local AI server that gives you the same capabilities as cloud APIs, except 100% free and private. U
> L28: * **Lemonade Server** installs a service you can connect to hundreds of great apps using standard OpenAI, Anthropic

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c0b85ee8b24c` · [字段定义](../../DATASET.md)*
