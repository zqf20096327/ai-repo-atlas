# IST-DASLab/disaggregated-quantization

⭐ 48 · Jupyter Notebook · 推送 2026-12-29 · [GitHub](https://github.com/IST-DASLab/disaggregated-quantization) · [官网](https://arxiv.org/abs/2609.26333) · 组织维护

**LLM 预填/解码分离量化的论文官方代码库**

配套 arXiv 论文的研究代码库，实现分解量化（DQ）：为 prefill 与 decode 两阶段分别训练计算格式、权重与存储布局，提出 QADD 量化感知蒸馏方法与 ODP 从 SSD 流式加载 prefill 权重的方案。仓库含训练、量化器、导出、vLLM 服务、评测驱动、CUDA/Triton 内核与绘图 notebook；复现实验面向 SLURM/容器集群环境（每节点 4 GPU、默认 2 节点），并给出格式与量化器标识对照表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- QADD 训练、阶段专属格式与 checkpoint 导出代码（qad/）
- 分解式 vLLM 服务与核心评测驱动（qad/serving、qad/eval）
- NVFP4 prefill、SSD offload 与 LUT2/LUT3 CUDA/Triton 内核基准
- 覆盖 Qwen 3 与 Gemma 3 多尺寸、NVFP4/LUT3/LUT2 格式的实验配置

## 适用场景

- 复现论文中 prefill/decode 分离量化的训练与评测
- 在 vLLM 服务中测试分离量化格式的精度
- 对已发布的 weight-only 量化 decoder 训练 NVFP4 prefiller

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L8: Prefill and decode reward different quantization choices: hardware-native low-precision
> L64: (270M, 1B, 4B, 12B), with NVFP4, LUT3 and LUT2 formats.
> L108: |qad/serving/, qad/eval/|Disaggregated vLLM serving and core benchmark drivers|

## 星数曲线

```mermaid
xychart-beta
    title "IST-DASLab/disaggregated-quantization 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-27", "2027-01-01"]
    y-axis "stars" 40 --> 49
    line [41, 42, 43, 44, 45, 46, 47, 48, 48]
```

2026-12-03 41 → 2027-01-01 48（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d8ebdee29160` · [字段定义](../../DATASET.md)*
