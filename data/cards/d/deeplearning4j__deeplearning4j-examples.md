# deeplearning4j/deeplearning4j-examples

⭐ 2,501 · Java · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/deeplearning4j/deeplearning4j-examples) · [官网](http://deeplearning4j.konduit.ai) · 组织维护

**JVM 深度学习库 DL4J 的官方示例代码集**

Eclipse Deeplearning4J 生态的示例仓库，由多个独立 Maven 项目组成，覆盖 SameDiff/DSP 编译执行、经典层 API、ND4J 线性代数与 DataVec ETL。示例内容包括前馈/CNN/RNN/VAE 网络、目标检测、风格迁移、NLP（Word2Vec、文本生成）、序列模型等，新版还加入 LLM 文本生成、VLM 文档理解、语音转写/合成、扩散模型与 GGUF/SafeTensors 模型导入示例。通过切换 nd4j.backend 属性可在 CPU、CUDA、Vulkan、Metal、TPU 等后端间切换。需要 Java 11+ 与 Maven 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 CNN/RNN/VAE/目标检测/NLP/序列模型等多类完整示例
- 支持 GGUF、SafeTensors、TorchScript、ONNX、TensorFlow 模型导入示例
- 通过 -Dnd4j.backend 切换 CPU/CUDA/Vulkan/Metal/ZLUDA/TPU/Hexagon 等后端
- OmniHub 模型中心支持从 DL4J zoo 与 HuggingFace Hub 下载预训练模型

## 适用场景

- 学习在 JVM 环境中构建和训练各类深度学习网络
- 为 Java 项目接入深度学习功能参考示例代码
- 在多种硬件加速后端上运行 JVM 深度学习应用

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L38: The **Eclipse Deeplearning4J** (DL4J) ecosystem is a set of projects intended to support all the needs of a JVM-bas
> L40: The DL4J stack comprises of:
> L41: - **SameDiff & DSP (Primary API)**: Automatic differentiation and compiled graph framework (Dynamic Shape Plans) po

## 星数曲线

```mermaid
xychart-beta
    title "deeplearning4j/deeplearning4j-examples 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-13", "2026-12-18", "2026-12-25", "2027-01-02"]
    y-axis "stars" 2500 --> 2505
    line [2503, 2504, 2503, 2502, 2501, 2501]
```

2026-12-04 2,503 → 2027-01-02 2,501（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `38ae774b2cc4` · [字段定义](../../DATASET.md)*
