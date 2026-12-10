# gladia-research-group/perseus

⭐ 38 · Rust · NOASSERTION · 推送 2026-11-24 · [GitHub](https://github.com/gladia-research-group/perseus) · [官网](https://arxiv.org/pdf/2611.04488) · 组织维护

**单 GPU 上全同态加密运行 transformer 推理的框架**

Perseus 在单块 GPU 上以全同态加密（CKKS）运行 transformer 及 CNN 推理，服务器只处理密文。模型、打包、非线性近似与 bootstrap 放置以普通 Python 编写，各模块经 CPU 记录后编译为程序，由 Rust + CUDA 运行时重放。支持 Llama-3-8B、Gemma-2-2B、GPT-2、BERT、ViT、ResNet-20、Whisper base.en 与 SANA-Sprint 文生图的加密推理；提供 reproduce 脚本与 Python API。结果基于单块 RTX PRO 6000（96 GB 显存档）测得，Llama-3-8B 需访问 meta-llama/Llama-3.1-8B 权重。由 Sapienza University of Rome、George Mason University 与 Paradigma 维护。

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

- 在单 GPU 上端到端加密运行 LLM/CNN/ViT/Whisper/文生图推理
- Rust + CUDA 的 CKKS 运行时 perseus-core，Python 编译后无 Python 关键路径
- TFHE 查找表（CKKS->TFHE->CKKS）实现 ReLU 符号、argmax 等精确查表
- 提供复现脚本与 128-bit 安全性评估材料

## 适用场景

- 在服务器不可见明文数据的前提下运行语言模型推理
- 复现论文中加密推理的基准时间与精度结果
- 研究同态加密下的模型打包与 bootstrap 放置方案

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L28: Perseus runs transformers under fully homomorphic encryption on a single GPU, so the server computes
> L30: placement are plain Python; each block is compiled into a program that a Rust + CUDA CKKS runtime
> L90: `perseus-core` is the CKKS runtime in `crates/`, written in Rust and CUDA. The table times its

## 星数曲线

```mermaid
xychart-beta
    title "gladia-research-group/perseus 星数(近 12 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10"]
    y-axis "stars" 19 --> 39
    line [20, 21, 24, 25, 28, 29, 33, 34, 36, 37, 38, 38]
```

2026-11-11 20 → 2026-12-10 38（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3f3b5e3f1728` · [字段定义](../../DATASET.md)*
