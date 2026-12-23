# vtnguyen04/neuralPilot

⭐ 10 · Python · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/vtnguyen04/neuralPilot) · [官网](https://vtnguyen04.github.io/neuralPilot/) · 个人维护

**自动驾驶 PyTorch 框架：规划/感知/分割/深度/世界模型一体化**

以 YAML 图引擎统一端到端轨迹规划、多任务感知、语义分割、单目深度、座舱监控与世界模型的 PyTorch 框架。支持按名称加载预训练权重（自动从 Hugging Face 下载缓存）、在自己数据集上训练多任务网络、导出 ONNX/TorchScript/TensorRT 10 四种运行时并保持同一 predict 输出接口。提供 Python API、CLI（train/predict/val/export/benchmark）与 18 个 YAML 声明的模型架构；GPU 推理推荐 CUDA 11.8/12.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个模型架构逐层以 YAML 声明，改配置即改模型
- 16 个预训练权重自动从 Hugging Face 下载缓存
- 统一 predict 接口覆盖 .pt/.onnx/.torchscript/.engine 四后端
- 提供 CommandAdapter 微调与自定义模型/数据集注册机制

## 适用场景

- 训练自定义端到端轨迹规划或多任务驾驶模型
- 在 Jetson 等边缘设备上以 TensorRT/ONNX 部署驾驶模型
- 复用预训练权重做语义分割、深度估计或 CIPO 检测

## 场景标签

`目标检测` `微调` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L5:  All-in-one PyTorch framework for self-driving.
> L33: NeuroPilot unifies end-to-end driving planners, multi-task perception, semantic segmentation, monocular depth, cabi

## 星数曲线

```mermaid
xychart-beta
    title "vtnguyen04/neuralPilot 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `06c67fa4093b` · [字段定义](../../DATASET.md)*
