# gladia-research-group/perseus

⭐ 44 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/gladia-research-group/perseus) · [官网](https://arxiv.org/pdf/2611.04488) · 组织维护

**面向隐私场景的全同态加密模型推理框架，支持单/多 GPU**

Perseus 是一个在完全同态加密（FHE）下运行 transformer 推理的全栈系统：服务器在看不到明文数据的条件下完成计算。Python 定义模型、打包方式、非线性近似与 bootstrap 放置，各模块编译为程序后由 Rust + CUDA 的 CKKS 运行时重放执行。支持 GPT-2、Llama-3、Gemma-2、BERT、ViT、ResNet、Whisper 编码器及 SANA-Sprint 文生图，支持单 GPU 与双 GPU（PCIe）拆分推理，密钥按 128 位安全等级估算。面向需要在加密数据上做推理的研究与工程场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python 建模 + Rust/CUDA CKKS 运行时编译重放，关键路径无 Python
- 支持多 GPU：双 RTX PRO 6000 PCIe 拆分前向，Llama-3-8B 128-token prefill 加速 1.69×
- CKKS→TFHE→CKKS 查找表实现 ReLU/argmax 等精确非线性
- 密钥切换密钥一半由 GPU 端 ChaCha12 种子再生，减少存储

## 适用场景

- 医疗/金融等敏感数据上运行加密的语言模型推理
- 加密状态下做文本、图像分类与语音转录
- 在密文上从文本提示生成图像
- FHE 机器学习推理的性能与安全性研究复现

## 场景标签

`图像生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L33: Perseus runs transformers under fully homomorphic encryption on a single GPU, so the server computes
> L35: placement are plain Python; each block is compiled into a program that a Rust + CUDA CKKS runtime
> L18:  A full-stack system for homomorphic model inference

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `fd67bb02d7af` · [字段定义](../../DATASET.md)*
