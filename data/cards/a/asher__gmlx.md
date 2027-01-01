# asher/gmlx

⭐ 60 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/asher/gmlx) · [官网](https://asher.github.io/gmlx/) · 个人维护

**Apple Silicon 本地运行 GGUF 模型的推理平台**

面向 macOS 的本地推理平台：直接加载 K-quant/IQ-quant GGUF 文件，在 Apple Silicon 的 Metal 内核上运行，无需格式转换。提供终端与浏览器聊天、OpenAI 与 Anthropic 兼容 API 服务、嵌入/重排/语音服务、图像与视频生成、ComfyUI 节点包，以及量化权重上的 LoRA 微调、RL、蒸馏与激活捕获。需 Apple Silicon Mac 且 macOS 26.2+，图像生成需 M3 芯片与 16 GB 内存。通过 Homebrew、uv 或 pip 安装。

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

- 直接加载 K-quant/IQ-quant GGUF，支持 56 种架构无需转换
- 单端口提供 OpenAI/Anthropic 兼容 API，含工具调用、结构化输出、视觉与音频
- 量化 GGUF 权重上的 LoRA 训练与 GRPO/DPO 等强化学习方法
- 一条命令为 12 个编码代理客户端（含 Claude Code、Codex）配置接入

## 适用场景

- 在 Mac 上本地对话和服务开源大模型
- 为本地模型跑 OpenAI 兼容 API 接入编码代理
- 本地 RAG 流水线中复用同一服务的嵌入与重排
- 在量化 GGUF 基座上做 LoRA 微调与偏好优化

## 场景标签

`推理引擎` `微调` `强化学习` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: Run, serve and fine-tune GGUF models natively on Apple Silicon.
> L11: gmlx is a local inference platform for macOS. Chat with an open model in
> L32: gmlx needs an Apple Silicon Mac with macOS 26.2 or newer. Install it with

## 星数曲线

```mermaid
xychart-beta
    title "asher/gmlx 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 51 --> 61
    line [52, 53, 54, 55, 56, 57, 58, 57, 58, 59, 60, 60]
```

2026-12-03 52 → 2027-01-01 60（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `c3c90557fc2d` · [字段定义](../../DATASET.md)*
