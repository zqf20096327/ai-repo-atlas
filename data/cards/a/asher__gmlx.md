# asher/gmlx

⭐ 58 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/asher/gmlx) · [官网](https://asher.github.io/gmlx/) · 个人维护

**给 Mac 开发者的本地 GGUF 推理平台：运行/服务/微调一体**

面向 macOS Apple Silicon 的本地推理平台：不经转换直接加载 K-quant/IQ-quant GGUF 文件，经 mlx-kquant 的 Metal 内核运行。提供终端与浏览器聊天、OpenAI 与 Anthropic 兼容 API 服务、嵌入/重排/语音服务、图像与视频生成、ComfyUI 集成，以及在量化 GGUF 权重上做 LoRA 训练、蒸馏与强化学习。要求 Apple Silicon Mac 与 macOS 26.2+，图像/视频生成需 M3 及以上芯片和 16/32 GB 内存。通过 Homebrew、uv 或 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接加载社区 K/IQ-quant GGUF，支持 56 种架构
- 本地服务器提供 OpenAI 与 Anthropic 兼容 API，含工具调用、视觉与音频
- 量化 GGUF 权重上的 LoRA 训练、蒸馏与 RL（Dr.GRPO/DPO 等）
- 一条命令配置 12 个编码 agent 客户端，支持 Apple 容器隔离运行

## 适用场景

- 在 Mac 上本地运行并服务 GGUF 模型
- 为本地 RAG 和语音应用提供嵌入与转写服务
- 在量化权重上做 LoRA 微调与偏好优化
- 本地生成图像视频并接入 ComfyUI 工作流

## 场景标签

`推理引擎` `微调` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L9: Run, serve and fine-tune GGUF models natively on Apple Silicon.
> L11: gmlx is a local inference platform for macOS. Chat with an open model in
> L16: It loads community K-quant and IQ-quant GGUF files without conversion,

## 星数曲线

```mermaid
xychart-beta
    title "asher/gmlx 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-26"]
    y-axis "stars" 49 --> 59
    line [50, 51, 52, 53, 54, 55, 56, 57, 58, 57, 58, 58]
```

2026-11-27 50 → 2026-12-26 58（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `d6ff2cbc6bbf` · [字段定义](../../DATASET.md)*
