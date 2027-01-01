# gladia-research-group/perseus

⭐ 44 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/gladia-research-group/perseus) · [官网](https://arxiv.org/pdf/2611.04488) · 组织维护

**在 GPU 上以全同态加密运行 Transformer 推理的框架**

Perseus 是一个全栈同态加密模型推理系统：模型、打包、非线性近似与 bootstrap 放置均用 Python 编写，编译后由 Rust + CUDA 的 CKKS 运行时重放，服务端全程接触不到明文数据。支持单 GPU 与双 GPU 推理，内置密钥在内核中再生、复数槽打包、CKKS->TFHE->CKKS 查找表等机制。支持加密文本生成、图像与句子分类、语音识别和文生图，提供 Python API 与复现脚本。运行依赖 NVIDIA GPU 与 CUDA。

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

- 在单 GPU/双 GPU 上端到端加密运行 Llama-3、Gemma-2、GPT-2、BERT、ViT、ResNet、Whisper、SANA-Sprint
- Python 定义模型并编译为程序，Rust + CUDA CKKS 运行时重放，关键路径无 Python
- CKKS->TFHE->CKKS 查找表实现精确符号/argmax/阈值判定
- 提供 Python API 与安全评估脚本（128-bit 格上攻击估计）

## 适用场景

- 在不暴露数据明文的前提下运行语言模型推理
- 加密环境下做图像/句子分类与语音识别
- 复现 FHE 推理研究实验结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L37: Perseus runs transformers under fully homomorphic encryption on a single GPU, so the server computes
> L39: placement are plain Python; each block is compiled into a program that a Rust + CUDA CKKS runtime
> L51: - **Python models, compiled.** GPT-2, Llama-3, BERT, ViT, ResNet-18 on ImageNet, ResNet-20 on CIFAR-10 and

## 星数曲线

```mermaid
xychart-beta
    title "gladia-research-group/perseus 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2027-01-01"]
    y-axis "stars" 33 --> 45
    line [34, 36, 37, 38, 39, 40, 41, 43, 44, 44]
```

2026-12-02 34 → 2027-01-01 44（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2d14991b217b` · [字段定义](../../DATASET.md)*
