# asher/gmlx

⭐ 60 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/asher/gmlx) · [官网](https://asher.github.io/gmlx/) · 个人维护

**macOS 上运行/服务/微调 GGUF 模型的本地推理平台**

面向 macOS（Apple Silicon）的本地推理平台：不经转换直接加载社区 K-quant 与 IQ-quant GGUF 文件，在基于 MLX 的 Metal 内核上运行。提供终端与浏览器聊天、兼容 OpenAI 与 Anthropic 的 API 服务、语音对话、图像与视频生成，以及基于量化 GGUF 权重的 LoRA 微调、偏好优化与蒸馏。附带菜单栏应用、Prometheus 指标、Apple 容器模式与 ComfyUI 节点包。要求 Apple Silicon Mac 与 macOS 26.2+，经 Homebrew/uv/pip 安装。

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

- 直接加载 K-quant/IQ-quant GGUF 文件，支持 56 种架构且无需转换
- 单端口提供 OpenAI/Anthropic 兼容 API、嵌入、重排序与语音服务
- 支持在量化 GGUF 权重上直接做 LoRA 训练与 GRPO/DPO 等偏好优化
- 一条命令为 12 个编码代理客户端配置接入，支持 Apple 容器隔离运行

## 适用场景

- 在 Apple Silicon Mac 上本地运行并服务 GGUF 大模型
- 为本地 RAG 流水线部署嵌入、重排序与语音端点
- 在量化 GGUF 模型上做 LoRA 微调与强化学习训练
- 本地生成图像与视频并接入 ComfyUI 工作流

## 场景标签

`推理引擎` `微调` `强化学习` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: Run, serve and fine-tune GGUF models natively on Apple Silicon.
> L12: the terminal or your browser, serve it over OpenAI and Anthropic compatible
> L16: It loads community K-quant and IQ-quant GGUF files without conversion,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `640aa2dfea3c` · [字段定义](../../DATASET.md)*
