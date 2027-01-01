# Camalzadeh/Avaaz

⭐ 4 · HTML · 推送 2026-12-24 · [GitHub](https://github.com/Camalzadeh/Avaaz) · [官网](https://ai-academy.jamalzadeh.me/avaaz/) · 组织维护

**阿塞拜疆手语手指字母识别模型训练与评测项目**

AI Academy 深度学习课程结业项目：用 MediaPipe 手部关键点训练 GRU 序列模型，与微调 ResNet18 RGB 模型对比，识别阿塞拜疆手语 32 个手指字母；测试集 macro-F1 0.939，两模型概率融合达 0.959。面向课程团队与研究复现者，README 给出 Kaggle 数据下载、Slurm GPU 作业流程、多种子训练、仅执行一次的测试脚本与跨域评测（AzSLD 原生手语者句子切片），并含 ONNX 导出、效率基准与浏览器演示。依赖 Kaggle token、约 8 小时 CPU 关键点提取与课程 GPU 服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MediaPipe 手部关键点 + GRU 序列模型识别 32 个手指字母
- GRU 与 ResNet18 概率融合，测试 macro-F1 0.959
- Slurm 脚本覆盖训练、评测、仅执行一次的测试与 ONNX 导出
- AzSLD 原生手语者句子片段的跨域迁移评测

## 适用场景

- 复现阿塞拜疆手语手指字母识别的完整训练与评测流程
- 研究孤立字母模型向原生手语者连贯拼打迁移的跨域表现
- 需要手部关键点序列分类与 ONNX 导出方案时参考

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Azerbaijani Sign Language (AzSL) recognition with deep learning.**
> L6: We train models that recognise the AzSL fingerspelling alphabet and study how well models trained on
> L48: Python 3.11 or newer. PyTorch is installed from the CUDA 12.8 index, which matches the course GPU server.

## 星数曲线

```mermaid
xychart-beta
    title "Camalzadeh/Avaaz 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-26", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `71e4344d2fb5` · [字段定义](../../DATASET.md)*
