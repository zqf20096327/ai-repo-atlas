# PytorchConnectomics/pytorch_connectomics

⭐ 202 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/PytorchConnectomics/pytorch_connectomics) · [官网](https://pytorchconnectomics.github.io/pytorch_connectomics/) · 组织维护

**电镜连接组学分割工具箱：训练、推理与评估流水线**

基于 PyTorch 的 2D/3D 连接组学分割工具箱，将流程组织为训练、推理、表征、解码、评估五个可组合阶段，由单一 CLI 统一调度且任意配置字段可从命令行覆盖。内置针对神经元、线粒体、突触、细胞核、血管、纤维等结构的教程配置，附带公开基准分数、预训练权重与 pytc-bench 数据评估管理工具，支持 Optuna 解码参数搜索与 ONNX 导出，从单 GPU 到多节点集群运行。安装提供自动脚本、LLM agent 辅助与手动三种路径。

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

- 五阶段可组合流水线：train→infer→decode→evaluate，单 CLI 调度
- 内置多尺度分割教程配置（神经元/线粒体/突触/细胞核等）
- 支持 Optuna 解码参数调优与 checkpoint 导出 ONNX
- 提供 coding agent 驱动的工作流命令（add-dataset/add-arch/debug）

## 适用场景

- 在电镜体数据上训练并评估神经元或线粒体分割模型
- 用已发布 checkpoint 对无标注新体数据做预测
- 在自己采集的 EM 体数据上微调或从头训练分割网络
- 对解码参数做 Optuna 扫描以优化实例分割指标

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L4: **Modern deep learning for 2D / 3D connectomics.** Train, run inference, decode, and evaluate segmentation pipelines
> L157: EM volume ─[train]─▶ checkpoint ─[infer]─▶ representation ─[decode]─▶ instances ─[evaluate]─▶ metrics
> L182: Actively developed and maintained by Donglai Wei's group at Boston College.

## 星数曲线

```mermaid
xychart-beta
    title "PytorchConnectomics/pytorch_connectomics 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 201 --> 203
    line [202, 202]
```

2026-11-24 202 → 2026-12-23 202（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `96110d16fc31` · [字段定义](../../DATASET.md)*
