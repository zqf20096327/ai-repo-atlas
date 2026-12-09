# mikevoets/jama16-retina-replication

⭐ 118 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/mikevoets/jama16-retina-replication) · [官网](https://doi.org/10.1371/journal.pone.0217541) · 个人维护

**用公开数据集复现 JAMA 2016 糖尿病视网膜病变检测研究**

对 JAMA 2016; 316(22) 深度学习眼底照片检测糖尿病视网膜病变方法的复现研究代码，因原研究未开源而重实现。使用 Kaggle EyePACS 训练、Messidor-2 评估，报告了与原研究 AUC 差异及原因分析。代码已移植到 TensorFlow 2/Keras 3，提供数据预处理脚本（eyepacs.sh/messidor2.sh）、训练、集成评估与自定义数据集评估流程，并发布训练好的模型。另提供基于 fork 仓库的 GPU 基准测试 Docker 镜像与 Kubernetes 部署示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发布复现研究的论文（doi:10.1371/journal.pone.0217541）与训练好的模型（figshare）
- 已移植至 TensorFlow 2/Keras 3 并重训练 10 模型集成，含新旧模型 AUC 对照
- 数据下载、预处理、训练、集成评估全流程脚本化
- 提供 tf_cnn_benchmarks 基准的 Docker 镜像与 Kubernetes 部署 yaml 生成

## 适用场景

- 复现或验证医学影像深度学习研究结果
- 在公开数据集上训练和评估视网膜病变分级模型
- 在自定义数据集上评估已训练的检测模型

## 场景标签

`目标检测` `科研工具` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L11: We have attempted to replicate the methods and reproduce the results in _Development and validation of a deep learn
> L46: Training runs on a CPU, but in practice needs a GPU. On Linux, install TensorFlow with GPU support with `$ pip inst

## 星数曲线

```mermaid
xychart-beta
    title "mikevoets/jama16-retina-replication 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-09"]
    y-axis "stars" 117 --> 119
    line [118, 118]
```

2026-11-26 118 → 2026-12-09 118（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `ffc6f5563c50` · [字段定义](../../DATASET.md)*
