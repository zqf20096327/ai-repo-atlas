# RemergentSky/ergotamine

⭐ 9 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/RemergentSky/ergotamine) · [官网](https://huggingface.co/RemergentSky/ergotamine-v5.7b) · 组织维护

**面向 Apple Silicon 本地运行的 Python/Rust/Swift 编码模型与蒸馏管线**

Remergent Sky 发布的开源权重编码模型（26.4B 总参数/3.4B 激活 MoE），从 Amazon-FMR/Ergo 蒸馏到 Inkling-2-Mini，专注 Python、Rust、Swift，支持 64K-128K 上下文。仓库同时提供可复现的蒸馏管线（LoRA SFT + on-policy DPO）、评测脚本、纯 CPU 的 GGUF 导出脚本，以及通过 Splash 在 macOS 上作为后台服务运行并接入 OpenAI 兼容接口的安装脚本。权重发布于 Hugging Face，含 Q8_0/Q6_K/Q4_K_M 三档量化，建议 24-64 GB 内存的 Mac。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 开源 GGUF 权重三档量化（Q8_0/Q6_K/Q4_K_M），面向 Apple Silicon 统一内存
- Python/Rust/Swift 三语言编码，64K-128K 上下文
- 提供 LoRA 适配器与纯 CPU 合并导出 GGUF 的脚本
- 附带评测 harness 与配对前沿 API 子代理基准脚本

## 适用场景

- 在 MacBook 上本地运行编码模型生成补丁
- 将本地模型接入 OpenAI 兼容编码代理分担 API 调用
- 复现蒸馏与 DPO 训练流程并导出自有 GGUF

## 场景标签

`代码生成` `微调` · 领域:编码与开发

## 证据(README 行号)

> L19: **`Ergotamine-Coder-26B-A3B`** *(Batch 01: `ergotamine`)* is a **3.4B-active local coding engine** and reproducible
> L21: Distilled from **`Amazon-FMR/Ergo`** (`1.1T` total / `55B` active MoE) into Apache-2.0 **`thinkingmachines/Inkling-
> L88: Published on Hugging Face at **`RemergentSky/Ergotamine-Coder-26B-A3B-GGUF`**:

## 星数曲线

```mermaid
xychart-beta
    title "RemergentSky/ergotamine 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 6 --> 10
    line [7, 9, 9]
```

2026-12-10 7 → 2026-12-17 9（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `23ee9f06803c` · [字段定义](../../DATASET.md)*
