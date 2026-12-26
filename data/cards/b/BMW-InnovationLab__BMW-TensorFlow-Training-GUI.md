# BMW-InnovationLab/BMW-TensorFlow-Training-GUI

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/BMW-InnovationLab/BMW-TensorFlow-Training-GUI) · 组织维护

**给开发者提供无代码 GUI 界面训练 TensorFlow 目标检测模型**

基于 TensorFlow 2 Object Detection API 的 Linux 图形化训练工具：用户放入已标注数据集即可启动训练，通过 Web GUI（端口 4200）设置超参数并用 TensorBoard 监控，训练所用网络取自 TensorFlow model zoo，默认基于 COCO 预训练权重微调。内置 Inference REST API 供下载后用 Swagger 测试。以 Docker Compose 部署，支持 CPU 与最多 2 GPU 架构，需 Ubuntu 22.04+、Docker 28+，GPU 训练需 NVIDIA 驱动 525+ 与 Container Toolkit；各服务仅监听 127.0.0.1 且无登录鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无代码 GUI 训练流程，从数据集准备到模型下载
- 基于 COCO 预训练权重的迁移学习，网络取自 TensorFlow model zoo
- 内置 Inference REST API 与 Swagger 测试，TensorBoard 监控与历史指标可视化
- 支持 CPU 与最多 2 GPU 训练，Docker Compose 一键部署

## 适用场景

- 标注自己的图像数据集后无需写代码训练目标检测模型
- 通过浏览器监控训练进度并下载模型用 REST API 测试
- 在 CPU 或 GPU 机器上以容器方式批量管理训练任务

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L5: This repository allows you to get started with training a State-of-the-art Deep Learning model with little to no con
> L10: - This repository is based on Tensorflow Object Detection API
> L16: - This repository support training on both **CPU** and on multiple **GPU** (up to 2 GPUs)

## 星数曲线

```mermaid
xychart-beta
    title "BMW-InnovationLab/BMW-TensorFlow-Training-GUI 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-25 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8222a68d6f29` · [字段定义](../../DATASET.md)*
