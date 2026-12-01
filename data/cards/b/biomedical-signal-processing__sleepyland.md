# biomedical-signal-processing/sleepyland

⭐ 54 · AMPL · MIT · 推送 2026-11-25 · [GitHub](https://github.com/biomedical-signal-processing/sleepyland) · [官网](https://youtube.com/playlist?list=PLl7J6NiydmVKJ2SAh7fTKaSK-JoPTgvG-&si=Tw0bxR_4i7JQwbzw) · 组织维护

**给研究人员/临床医生做睡眠分期自动分析的评测工具箱**

基于 Python 的 Web 应用，对大规模睡眠数据集执行自动化 FAIR 睡眠分期分析：内置 YASA、U-Sleep、DeepResNet、SleepTransformer 四个分期模型，支持单通道（EEG 或 EOG）与多通道（EEG+EOG）配置，在 NSRR 数据集上做模型训练/验证/测试并在开放数据集上评估泛化性。全部处理在本地 CPU 上运行，通过 Docker Compose 部署，浏览器访问 GUI；另提供轻量版 SLEEPYLAND-PLUS 用于分期用户自己的 EDF 记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 YASA、U-Sleep、DeepResNet、SleepTransformer 四个睡眠分期模型
- 覆盖 16 个 NSRR 数据集的训练/验证/测试与多个开放数据集的域外测试
- 全部分析在本地 CPU 运行，数据不离开本机
- 支持用户自备 EDF 文件的分析与标注导出（SOMNOmedics/Compumedics）

## 适用场景

- 在标准化 NSRR 数据集上对不同睡眠分期模型做基准评测与对比
- 将自己的 PSG 记录（EDF）交给模型自动分期
- 睡眠研究论文中需要可复现模型评估流程时使用

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **SLEEPYLAND** is a Python-based web application developed for the automated FAIR sleep staging analysis of large sl
> L90: > All the exposed sleep staging models run locally on your CPU (GPU support is not available). As a result, some mo
> L98: |**YASA**|A lightweight, open-source package for sleep staging, offering rapid sleep analysis using EEG/EOG/EMG sig

## 星数曲线

```mermaid
xychart-beta
    title "biomedical-signal-processing/sleepyland 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 51 --> 55
    line [52, 53, 54, 52, 54, 54]
```

2026-10-29 52 → 2026-12-01 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8ee81c6c7982` · [字段定义](../../DATASET.md)*
