# gladia-research-group/perseus

⭐ 44 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/gladia-research-group/perseus) · [官网](https://arxiv.org/pdf/2611.04488) · 组织维护

**面向研究者的全同态加密模型推理框架，支持单/多 GPU**

Perseus 在全同态加密（CKKS）下于 GPU 上运行 transformer 推理，服务器对明文数据不可见。模型、打包、非线性近似与 bootstrap 布置以纯 Python 描述，各块编译后由 Rust + CUDA CKKS 运行时重放。内置 GPT-2、Llama-3、BERT、ViT、ResNet、Whisper 编码器与 SANA-Sprint 文生图等实现，支持双 GPU 前向切分与 CKKS→TFHE→CKKS 查找表，并提供 Python API；论文由 Sapienza 罗马大学与 George Mason 大学等参与。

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

- Python 定义模型，编译为 Rust + CUDA CKKS 运行时程序重放
- 支持单 GPU 与双 GPU（PCIe）加密推理，Llama-3-8B 128-token prefill 双 GPU 26.7 s
- 支持加密语言建模、图像/句子分类、语音转写与文生图（flow matching）
- 内核内密钥再生（ChaCha12 种子）与打包感知 bootstrap 布置

## 适用场景

- 在不向服务器暴露明文的前提下运行 LLM 推理
- 加密状态下对图像或句子做分类
- 加密语音转文字与文本生成图像的实验
- 复现 FHE 推理相关论文结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L33: Perseus runs transformers under fully homomorphic encryption on a single GPU, so the server computes
> L35: placement are plain Python; each block is compiled into a program that a Rust + CUDA CKKS runtime
> L47: - **Python models, compiled.** GPT-2, Llama-3, BERT, ViT, ResNet-18 on ImageNet, ResNet-20 on CIFAR-10 and

## 星数曲线

```mermaid
xychart-beta
    title "gladia-research-group/perseus 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-28"]
    y-axis "stars" 32 --> 45
    line [33, 34, 36, 37, 38, 39, 40, 41, 43, 44, 44]
```

2026-11-29 33 → 2026-12-28 44（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `57e8cbc09599` · [字段定义](../../DATASET.md)*
