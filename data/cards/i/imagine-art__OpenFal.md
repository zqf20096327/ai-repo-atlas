# imagine-art/OpenFal

⭐ 20 · JavaScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/imagine-art/OpenFal) · [官网](https://imagine-art.github.io/OpenFal/) · 组织维护

**自托管的开源 fal.ai 替代：统一 AI 媒体推理网关**

由 ImagineArt 开源（Apache-2.0）的生成式媒体云栈：通过统一 API 运行图像、视频、语音、音乐与 3D 模型，提供实时端点、持久队列（按 job ID/webhook 取回结果、防重复计费的重试）、多模型链式工作流与供应商路由。可在自有 NVIDIA/Apple Silicon GPU 上自托管开源模型，也可用自有 API key 接入商业模型。面向需要自建生成媒体基础设施的团队与创意应用。目前 v1 尚在开发中，暂无可安装的服务器或 SDK 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 统一 API 调用开源模型（FLUX/Wan/Whisper/Kokoro/Trellis）与托管模型（Kling/Seedance/Veo/MiniMax）
- 持久队列与重试安全：按 job ID 或 webhook 取回结果，避免重复计费
- 自托管 GPU worker：支持 NVIDIA/Apple Silicon，可运行 ComfyUI、Diffusers、自定义 Python 容器与 LoRA
- 提供 CLI 与 MCP 接口，可由 AI 编码代理触发媒体管线

## 适用场景

- 自托管生成式媒体推理，避免经由第三方云传输提示与素材
- 用自有 API key 混合调度本地 GPU 与托管商业模型
- 为创意工具提供低延迟实时生成端点
- 从应用、终端或 AI 编码代理触发多模型媒体工作流

## 场景标签

`推理引擎` `模型网关` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L12:  Run AI image, video, speech, music, and 3D models through one unified API, fast real-time endpoints, durable queue
> L29: - **One Unified API for Image, Video, Audio & 3D:** Call open models (FLUX, Wan, Whisper, Kokoro, Trellis) and host
> L23: > **Building v1 in public:** OpenFal is actively being designed and built in the open by ImagineArt. There is no se

## 星数曲线

```mermaid
xychart-beta
    title "imagine-art/OpenFal 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 20
    line [4, 18, 19, 19]
```

2026-12-28 4 → 2027-01-02 19（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2a3bc542bf21` · [字段定义](../../DATASET.md)*
