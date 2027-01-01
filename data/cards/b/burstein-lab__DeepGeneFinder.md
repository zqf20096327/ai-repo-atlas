# burstein-lab/DeepGeneFinder

⭐ 11 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/burstein-lab/DeepGeneFinder) · 组织维护

**细菌基因组与宏基因组的深度学习基因识别工具**

面向细菌基因组与宏基因组的深度学习基因识别（gene calling）命令行工具：预测基因的精确起止位点，自动检测遗传密码表 11、4、25，支持被 contig 边缘截断的基因，包内含 7 个模型（默认模型与按速度换精度的预设）。提供 PyPI 安装与可选的 C++/TensorRT GPU 引擎，另支持 Docker 镜像与 git clone 安装。训练与基准测试基于细菌，论文另评估古菌；模型权重许可为 CC BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预测基因精确起止位点，自动检测遗传密码表 11/4/25
- --partial-genes 支持宏基因组中被截断的基因
- 可选 C++/TensorRT GPU 引擎，pip 自动携带 CUDA/TensorRT
- 包内含 7 个模型，可用 --model 切换

## 适用场景

- 对细菌基因组做基因注释并输出 GFF3/TSV/蛋白质文件
- 宏基因组组装或 MAG 的基因预测（含截断基因）
- 判断基因组使用哪张翻译表

## 场景标签

 · 领域:生物信息/基因组学

## 证据(README 行号)

> L12: DeepGeneFinder (DGF) calls genes with exact starts and stops, detects genetic codes 11, 4 and 25 automatically, cal
> L36: Linux x86-64 and Python 3.10 to 3.14 (3.10 to 3.13 with the GPU engine). With an NVIDIA GPU (Turing or newer), the

## 星数曲线

```mermaid
xychart-beta
    title "burstein-lab/DeepGeneFinder 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 8 --> 12
    line [9, 11, 11]
```

2026-12-27 9 → 2027-01-01 11（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2b7324668edf` · [字段定义](../../DATASET.md)*
