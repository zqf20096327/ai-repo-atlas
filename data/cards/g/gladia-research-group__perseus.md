# gladia-research-group/perseus

⭐ 43 · Rust · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/gladia-research-group/perseus) · [官网](https://arxiv.org/pdf/2611.04488) · 组织维护

**在 GPU 上以全同态加密运行 transformer 推理的框架**

Perseus 是一个全同态加密模型推理框架：模型、打包、非线性近似与 bootstrap 放置均以 Python 编写，每个块被编译为程序后由 Rust + CUDA 的 CKKS 运行时（perseus-core）回放，服务器在不接触明文数据的情况下完成计算。支持单 GPU 与多 GPU 推理，附带 Python API 与 GPT-2、Llama-3-8B、BERT、ViT、ResNet-20、Whisper、SANA-Sprint 等示例模型。需要 NVIDIA GPU（README 中的结果基于 RTX PRO 6000），并按 128-bit 安全级别评估密钥。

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

- Python 模型编译为程序，由 Rust + CUDA CKKS 运行时回放
- 支持单 GPU 与双 GPU 加密推理（prefill 跨两张 GPU 切分）
- CKKS→TFHE→CKKS 查找表实现符号/argmax 等非线性
- 覆盖语言建模、图像与句子分类、语音转写、文本生图

## 适用场景

- 在服务器上对加密的文本/图像/音频数据运行模型推理而不接触明文
- 复现加密推理（Encrypted GPT-2 Speedrun）的基准结果
- 研究同态加密下的 transformer 解码与 bootstrap 放置策略

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18:  A full-stack system for homomorphic model inference
> L32: Perseus runs transformers under fully homomorphic encryption on a single GPU, so the server computes
> L34: placement are plain Python; each block is compiled into a program that a Rust + CUDA CKKS runtime

## 星数曲线

```mermaid
xychart-beta
    title "gladia-research-group/perseus 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 27 --> 44
    line [28, 29, 33, 34, 36, 37, 38, 39, 40, 41, 43, 43]
```

2026-11-20 28 → 2026-12-19 43（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `197cad76100d` · [字段定义](../../DATASET.md)*
