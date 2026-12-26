# PytorchConnectomics/pytorch_connectomics

⭐ 203 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/PytorchConnectomics/pytorch_connectomics) · [官网](https://pytorchconnectomics.github.io/pytorch_connectomics/) · 组织维护

**电镜连接组学分割工具箱：训练、推理、解码、评估**

基于 PyTorch 的电镜（EM）连接组学分割工具箱，覆盖训练、推理、解码、评估四阶段流水线，通过单一 CLI 调度并支持 YAML 配置的命令行全字段覆盖。内置 MedNeXt 架构，提供多个公开基准（Lucchi++、MitoEM、SNEMI3D、CREMI 等）的教程配置、示例数据下载、预训练检查点与基准结果，支持从单卡到多节点集群训练，并可导出 ONNX 与用 Optuna 调优解码参数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五阶段可组合流水线：train/infer/decode/evaluate/tune，单 CLI 调度
- 内置 MedNeXt 架构，仅依赖 PyTorch，提供公开基准分数与预训练检查点
- 支持 ONNX 导出与 CPU ABISS worker 部署
- 支持通过 claude/codex CLI 驱动安装与工作流配置

## 适用场景

- 分割电镜体数据中的神经元、线粒体、突触等结构
- 在公开基准上复现训练并评估分割指标
- 在自己的 EM 体数据上微调已发布检查点
- 用 ONNX 导出模型部署到独立 worker 做分块分割

## 场景标签

`目标检测` `微调` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L4: **Modern deep learning for 2D / 3D connectomics.** Train, run inference, decode, and evaluate segmentation pipelines
> L162: EM volume ─[train]─▶ checkpoint ─[infer]─▶ representation ─[decode]─▶ instances ─[evaluate]─▶ metrics

## 星数曲线

```mermaid
xychart-beta
    title "PytorchConnectomics/pytorch_connectomics 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 201 --> 204
    line [202, 203, 203]
```

2026-11-27 202 → 2026-12-26 203（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `192ad5d838c1` · [字段定义](../../DATASET.md)*
