# SonySemiconductorSolutions/mct-model-optimization

⭐ 452 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/SonySemiconductorSolutions/mct-model-optimization) · [官网](https://sonysemiconductorsolutions.github.io/mct-model-optimization/) · 组织维护

**面向开发者的神经网络量化压缩工具库**

Sony 半导体开源的模型压缩工具库（Python 包），对预训练浮点模型（PyTorch/Keras）执行面向受限硬件的量化优化。提供 PTQ、GPTQ、QAT 三种量化流程，配合混合精度搜索、图优化、结构化剪枝、无数据量化（Data Generation）、TensorBoard 可视化与 XQuant 可解释性报告。通过 TPC（Target Platform Capabilities）描述目标硬件约束实现硬件感知优化，并与 IMX500 Converter 配套测试。需 Python>=3.10 与 PyTorch>=2.3 或 Tensorflow>=2.14，以 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 PTQ/GPTQ/QAT 三种量化流程，覆盖不同计算成本
- TPC 机制描述目标硬件约束，实现硬件感知量化
- 混合精度搜索、结构化剪枝、无数据量化（Data Generation）
- XQuant 可解释性报告与 TensorBoard 调试可视化

## 适用场景

- 将 32 位浮点模型量化为 8 位（或更低）定点模型用于边缘部署
- 在没有训练数据时用 Data Generation 生成合成图像做量化
- 针对特定目标硬件做混合精度量化
- 剪枝压缩 ResNet50 等模型参数并对比精度

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L13: Pip install the model compression toolkit package in a Python>=3.10 environment with PyTorch>=2.3 or Tensorflow>=2.
> L44: MCT offers a range of powerful features to optimize models for efficient edge deployment. These supported features 
> L58: 🎯 **TPC (Target Platform Capabilities)**. Describes the target hardware’s constrains, for which the model optimizat

## 星数曲线

```mermaid
xychart-beta
    title "SonySemiconductorSolutions/mct-model-optimization 星数(近 5 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-21", "2026-12-03", "2026-12-13"]
    y-axis "stars" 449 --> 453
    line [450, 451, 450, 452, 452]
```

2026-11-14 450 → 2026-12-13 452（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `7b3093297079` · [字段定义](../../DATASET.md)*
