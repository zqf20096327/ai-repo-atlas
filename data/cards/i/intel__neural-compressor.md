# intel/neural-compressor

⭐ 2,742 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/intel/neural-compressor) · [官网](https://intel.github.io/neural-compressor/) · 组织维护

**面向深度学习开发者的低比特模型量化与压缩 Python 库**

Intel 开源的 Python 库，提供权重量化（Weight-Only、FP8、MX/NVFP4）、量化感知训练、量化感知蒸馏、剪枝等模型压缩技术，支持 PyTorch 与 JAX 后端，并可集成 AutoRound 对 LLM/VLM 做低精度量化。硬件方面对 Intel Gaudi、Core Ultra、Xeon、Arc 等做过广泛测试，对 AMD/ARM CPU 与 NVIDIA GPU 仅有限测试。通过 pypi 分包安装（neural-compressor-pt / -jax），提供模型无关的 checkpoint 量化模式，可不解载模型直接量化权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 INT8/FP8/MXFP8/INT4/MXFP4/NVFP4 等低精度数据类型的量化
- 模型无关量化模式：直接量化 checkpoint 权重而无需加载模型
- 覆盖量化感知训练与量化感知蒸馏、Auto Tune 模块
- 提供 PyTorch 与 JAX 两套扩展 API 及文档与示例

## 适用场景

- 将本地部署的 LLM 量化到 MXFP4/INT4 以降低推理开销
- 在 Intel Gaudi/Xeon 等硬件上做 FP8 量化推理
- 对视觉或语言模型执行量化感知训练与蒸馏

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L2:  An open-source Python library supporting popular model compression techniques on mainstream deep learning framework
> L14: Intel® Neural Compressor aims to provide popular model compression techniques such as Weight-Only Quantization, FP8
> L17: across diverse quantization techniques and low-precision data types through integration with AutoRound.

## 星数曲线

```mermaid
xychart-beta
    title "intel/neural-compressor 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 2733 --> 2743
    line [2734, 2735, 2734, 2735, 2737, 2738, 2741, 2742, 2742]
```

2026-11-24 2,734 → 2026-12-23 2,742（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8744d66c8bb8` · [字段定义](../../DATASET.md)*
