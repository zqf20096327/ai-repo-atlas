# Zrn59/ComfyUI-GGUF-Next

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Zrn59/ComfyUI-GGUF-Next) · [官网](https://zrn59.me) · 个人维护

**ComfyUI 的 GGUF 量化模型加载节点：低显存跑扩散模型**

city96/ComfyUI-GGUF 的 fork，为 ComfyUI 提供六个 GGUF 加载节点，支持全部 35 种 ggml 存储类型（26 种量化）的扩散模型与文本编码器，在 torch 中于 GPU 上直接处理，无需转换文件。0.2 版重写内部架构：NVIDIA GPU 逐权重编译融合反量化内核、支持 INT8 矩阵乘、内存映射大文件、GGUF 保存/合并节点，并新增 GPT-OSS、Ming-Image 等文本编码器。节点 ID、输入与类别与上游一致，旧工作流可直接打开；提供 GGUF Legacy Processing 节点复现 v0.1.3 输出。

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

- 支持全部 35 种 ggml 存储类型，其中 26 种量化，torch 内 GPU 处理
- NVIDIA GPU 逐权重编译融合反量化内核，LoRA 步耗时降低约三分之一
- GGUF 权重从文件内存映射读取，支持大于内存的模型（如 14.6 GiB LTX-2.5）
- 提供 GGUF Inspect、Backend Options、Legacy Processing 等新节点

## 适用场景

- 在 4 GB 显存的笔记本 GPU 上跑 Q4_K_M 量化的扩散模型
- 为 ComfyUI 工作流加载 IQ/TQ 等 35 种 ggml 量化类型的模型
- 需要保存或合并 GGUF 模型的 ComfyUI 工作流
- 复现 city96/ComfyUI-GGUF 旧版本生成的图像

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L7: GGUF loader nodes for ComfyUI. A regular GGUF file (Q4_K_M, Q8_0, any quant) stays packed in memory, and its layers 
> L34: This is a fork of city96/ComfyUI-GGUF with more quant types, more diffusion models and more text encoders. Node IDs

## 星数曲线

```mermaid
xychart-beta
    title "Zrn59/ComfyUI-GGUF-Next 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 21
    line [10, 12, 13, 15, 17, 20, 20]
```

2026-12-02 10 → 2026-12-31 20（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `0653437ba957` · [字段定义](../../DATASET.md)*
