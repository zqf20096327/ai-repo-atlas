# google/deepsomatic

⭐ 330 · BSD-3-Clause · 推送 2026-12-01 · [GitHub](https://github.com/google/deepsomatic) · 组织维护

**面向基因组研究的体细胞变异检测深度学习流程**

DeepVariant 的扩展，用于从肿瘤-正常配对或仅肿瘤测序数据中检测体细胞变异：读取 BAM/CRAM 格式的比对序列，生成 pileup 图像张量，经卷积神经网络分类后输出标准 VCF/gVCF 文件。与 DeepVariant 集成以复用其端到端测试与功能开发体系。支持 Illumina WGS/WES、PacBio、ONT、FFPE 等多种测序技术的案例研究。以 Docker/Singularity 运行，要求 Unix-like 系统与 Python 3.10。声明非医疗设备、不可用于临床。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 tumor-normal 与 tumor-only 测序数据检测体细胞变异
- 读取 BAM/CRAM 比对序列，输出 VCF/gVCF 标准格式
- 覆盖 Illumina WGS/WES、PacBio、ONT、FFPE 等测序平台案例
- 内置基于 gnomAD/CoLoRSdb/1000 Genomes 的 GRCh38 Panel of Normals 数据集

## 适用场景

- 对肿瘤-正常配对测序数据做体细胞变异检测
- 仅肿瘤样本的变异检测并区分 germline/somatic
- 跨多种测序技术（短读/长读/FFPE）的变异调用流程复现

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: DeepSomatic is an extension of deep learning-based variant caller
> L10: tensors from them, classifies each tensor using a convolutional neural network,
> L13: DeepSomatic supports somatic variant-calling from tumor-normal and tumor-only

## 星数曲线

```mermaid
xychart-beta
    title "google/deepsomatic 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-21", "2026-11-26", "2026-12-04", "2026-12-05"]
    y-axis "stars" 325 --> 331
    line [327, 326, 327, 328, 327, 328, 329, 330]
```

2026-11-02 327 → 2026-12-05 330（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0e6b6912baf8` · [字段定义](../../DATASET.md)*
