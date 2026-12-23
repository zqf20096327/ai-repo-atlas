# gladia-research-group/perseus

⭐ 44 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/gladia-research-group/perseus) · [官网](https://arxiv.org/pdf/2611.04488) · 组织维护

**面向研究者的全同态加密 Transformer 推理框架（GPU）**

Perseus 是一个在 GPU 上运行全同态加密（FHE）模型推理的全栈系统：Python 中定义模型、打包方式、非线性近似与 bootstrap 放置，编译为程序后由 Rust + CUDA 的 CKKS 运行时重放。支持 Llama-3-8B、Gemma-2-2B、GPT-2、BERT、ViT、ResNet-20、Whisper 编码器等模型的加密推理，并提供文本生成图像（SANA-Sprint）的 flow matching 路径与 Python API。支持单 GPU 与多 GPU 拆分前向计算，密钥按 128 位安全等级估计。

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

- 加密状态下运行 Llama-3-8B、GPT-2、BERT、ViT、Whisper、ResNet-20 等模型推理
- 支持单 GPU 与双 GPU（PCIe）前向拆分及 1/2/4/8 GPU 扩展
- CKKS→TFHE→CKKS 查找表实现精确符号/argmax 等非线性
- 提供 Python API 定义模型并编译为 Rust + CUDA 运行时程序

## 适用场景

- 在服务器不接触明文数据的前提下运行模型推理
- 复现 FHE 模型推理的基准实验结果
- 研究加密推理中的打包与 bootstrap 放置策略

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L32: Perseus runs transformers under fully homomorphic encryption on a single GPU, so the server computes
> L34: placement are plain Python; each block is compiled into a program that a Rust + CUDA CKKS runtime
> L43: - **Python models, compiled.** GPT-2, Llama-3, BERT, ViT, ResNet-20 on CIFAR-10 and SANA-Sprint (with its

## 星数曲线

```mermaid
xychart-beta
    title "gladia-research-group/perseus 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 27 --> 45
    line [28, 29, 33, 34, 36, 37, 38, 39, 40, 41, 43, 44, 44]
```

2026-11-24 28 → 2026-12-23 44（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4bb84a53eb24` · [字段定义](../../DATASET.md)*
