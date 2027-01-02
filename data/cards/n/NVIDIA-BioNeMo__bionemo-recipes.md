# NVIDIA-BioNeMo/bionemo-recipes

⭐ 889 · Python · 推送 2027-01-01 · [GitHub](https://github.com/NVIDIA-BioNeMo/bionemo-recipes) · [官网](https://nvidia-bionemo.github.io/bionemo-recipes/) · 组织维护

**生物基础模型训练配方库：供研究者扩展适配模型**

面向生物基础模型训练社区提供带 TransformerEngine 层的模型检查点与训练配方（recipes），覆盖 ESM2、AMPLIFY、Geneformer、Llama3 等模型，展示 FP8/MXFP8/NVFP4 低精度训练、megatron-FSDP、上下文并行与序列打包等扩展手段；兼容 HuggingFace Accelerate、PyTorch Lightning 与原生 PyTorch。每个 recipe 为自包含 Docker 容器，模型检查点经 Hugging Face Hub 分发，可从单卡原型扩展到多节点训练。README 声明它不提供大而全的训练框架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供带 TE 层的 HuggingFace 兼容模型检查点（ESM-2、Geneformer、AMPLIFY 等）
- 训练配方支持 FP8、MXFP8、NVFP4 低精度与 FSDP2/mFSDP 扩展
- 每个 recipe 为自包含 Docker 容器，含基准吞吐数据
- 附可解释性工具（稀疏自编码器训练、特征分析）

## 适用场景

- 在单卡工作站上用 LoRA 微调 ESM2/Evo2 做分类任务
- 把生物基础模型原型从单卡扩展到多节点训练
- 为新生物模型架构编写自包含训练配方并导出 HF 检查点

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: BioNeMo Recipes provides an easy path for the biological foundation model training community to scale up transformer
> L36: - **Framework compatibility**: Works with popular frameworks like HuggingFace Accelerate, PyTorch Lightning, and va
> L105: Self-contained training examples demonstrating best practices for scaling biological foundation models. Each recip

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-BioNeMo/bionemo-recipes 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 876 --> 890
    line [877, 878, 879, 880, 882, 883, 889, 889]
```

2026-12-03 877 → 2027-01-02 889（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `01976027ba51` · [字段定义](../../DATASET.md)*
