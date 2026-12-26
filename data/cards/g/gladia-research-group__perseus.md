# gladia-research-group/perseus

⭐ 44 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/gladia-research-group/perseus) · [官网](https://arxiv.org/pdf/2611.04488) · 组织维护

**在 GPU 上运行全同态加密 Transformer 推理的全栈框架**

Perseus 在单个或多个 GPU 上以全同态加密（FHE）运行 transformer 推理，服务器对数据全程不可见明文。模型、打包方式、非线性近似与 bootstrap 位置以 Python 编写，编译为由 Rust + CUDA CKKS 运行时执行的程序。支持的模型包括 GPT-2、Llama-3-8B、Gemma-2-2B、BERT、ViT、ResNet、Whisper base.en 编码器及 SANA-Sprint 文生图（flow matching）。机制包括复杂槽位利用（Cachemir 打包）、感知打包的 bootstrap 放置、核内密钥再生、CKKS→TFHE→CKKS 查找表，以及基于格攻击估计的 128-bit 安全性核验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单/双 GPU 全同态加密端到端推理（Llama-3-8B 128-token prefill 双 GPU 29.0s）
- 复杂槽 Cachemir 打包与 packing/magnitude 感知 bootstrap 放置（GPT-2 每 token 416 次 bootstrap）
- CKKS→TFHE→CKKS 可编程 bootstrap 查找表（ReLU sign、argmax、阈值）
- 支持文本生成、图像/句子分类、语音识别与文生图等多类模型

## 适用场景

- 云端加密推理：服务器不可见用户数据的语言模型推理
- 加密图像分类与句子分类（BERT/ViT/ResNet）
- 加密语音转文本（Whisper base.en）
- 加密文本生成图像（SANA-Sprint flow matching）

## 场景标签

`图像生成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L33: Perseus runs transformers under fully homomorphic encryption on a single GPU, so the server computes
> L44: - **Python models, compiled.** GPT-2, Llama-3, BERT, ViT, ResNet-18 on ImageNet, ResNet-20 on CIFAR-10 and
> L65: One NVIDIA RTX PRO 6000, 128-bit security. Prior results on their own hardware, or replicated on

## 星数曲线

```mermaid
xychart-beta
    title "gladia-research-group/perseus 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-26"]
    y-axis "stars" 32 --> 45
    line [33, 34, 36, 37, 38, 39, 40, 41, 43, 44, 44]
```

2026-11-27 33 → 2026-12-26 44（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `242821ea7625` · [字段定义](../../DATASET.md)*
