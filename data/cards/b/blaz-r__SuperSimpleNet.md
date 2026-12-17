# blaz-r/SuperSimpleNet

⭐ 190 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/blaz-r/SuperSimpleNet) · 组织维护

**表面缺陷检测研究模型：统一无监督与监督训练**

论文 SuperSimpleNet 的官方实现（ICPR 2024，扩展版发表于 JIMS 2025），面向表面缺陷检测任务。提供训练、评估与性能基准测试脚本，支持 MVTec、VisA、KSDD2、SensumSODF 四个数据集的下载与准备脚本，检查点发布在 HuggingFace 与 GDrive。使用 conda + requirements.txt 部署环境，wandb 日志可选，提供 Slurm 脚本用于集群运行。论文结果基于单次运行的权重，不保证与报告均值完全一致。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 MVTec/VisA/KSDD2/SensumSODF 四数据集的准备、训练与评估脚本
- 检查点发布于 HuggingFace 与 GDrive，含混合监督 ratio 子目录
- 提供推理速度、吞吐、内存、FLOPs 的性能基准代码
- 无监督 ICPR 版本已集成进 Anomalib 库

## 适用场景

- 在工业表面图像上训练缺陷检测模型
- 复现论文在四个数据集上的评估结果
- 在自己的无监督或监督数据集上选择推荐参数训练

## 场景标签

 · 领域:计算机视觉/工业缺陷检测

## 证据(README 行号)

> L7: Original: SuperSimpleNet : Unifying Unsupervised and Supervised Learning for Fast and Reliable Surface Defect Detect
> L90: Possible dataset names are: `mvtec`, `visa`, `sensum`, and `ksdd2`.

## 星数曲线

```mermaid
xychart-beta
    title "blaz-r/SuperSimpleNet 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 189 --> 191
    line [190, 190]
```

2026-12-16 190 → 2026-12-17 190（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `405e0f017a27` · [字段定义](../../DATASET.md)*
