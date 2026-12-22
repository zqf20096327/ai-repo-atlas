# PytorchConnectomics/pytorch_connectomics

⭐ 202 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/PytorchConnectomics/pytorch_connectomics) · [官网](https://pytorchconnectomics.github.io/pytorch_connectomics/) · 组织维护

**电镜连接组学分割工具箱：训练/推理/解码/评估流水线**

基于 PyTorch 的 EM 连接组学分割工具箱，将流程拆为 train/infer/decode/evaluate/tune 五个可组合阶段，由单一 CLI 调度，任意配置字段可从命令行覆盖。附各数据集教程（神经元、线粒体、突触、囊泡、细胞核等基准），预训练 EMNeuron 模型可零样本推理与微调，解码参数可用 Optuna 扫描。提供自动、LLM 辅助（需 claude/codex CLI）、手动三种安装路径；研究工作流另行开发，不含在本发行版中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- train/infer/decode/evaluate/tune 五阶段可组合流水线，单一 CLI 调度
- 预训练 EMNeuron 模型支持零样本推理与微调（权重在 Hugging Face）
- just 命令覆盖数据下载、训练、推理、评估与 TensorBoard 监控
- 支持 claude/codex 编码 agent 驱动安装与工作流扩展

## 适用场景

- 对 EM 电镜体数据训练线粒体/神经元分割模型
- 用预训练模型对新体数据直接推理，无需标注
- 在 Lucchi++/CREMI/MitoEM 等基准上复现与评估分割
- 用 Optuna 扫描解码参数以优化实例分割指标

## 场景标签

`目标检测` `微调` `模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L4: **Modern deep learning for 2D / 3D connectomics.** Train, run inference, decode, and evaluate segmentation pipelines
> L141: EM volume ─[train]─▶ checkpoint ─[infer]─▶ representation ─[decode]─▶ instances ─[evaluate]─▶ metrics

## 星数曲线

```mermaid
xychart-beta
    title "PytorchConnectomics/pytorch_connectomics 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 201 --> 203
    line [202, 202]
```

2026-11-23 202 → 2026-12-22 202（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `50a039e63e84` · [字段定义](../../DATASET.md)*
