# YosefLab/scviva-tools

⭐ 19 · Python · BSD-3-Clause · 推送 2026-12-24 · [GitHub](https://github.com/YosefLab/scviva-tools) · [官网](https://yoseflab.github.io/scviva-tools/) · 组织维护

**面向空间转录组学研究的统一 Python 分析工具包**

基于 scvi-tools 构建的空间转录组学分析工具包，将七个模型作为一等公民统一到一个 pip 包中：scVIVA（niche 感知表示学习）、DestVI/Stereoscope（细胞类型去卷积）、ResolVI（噪声与偏差校正）、GIMVI（基因插补）、Tangram（scRNA-seq 映射到空间坐标）、Harreman（代谢交换与细胞通讯推断）。提供 scanpy 风格的 tl/pl 下游分析接口与懒加载机制避免重型可选依赖被提前导入，附用户指南与教程文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一整合七个空间转录组学模型（scVIVA、DestVI、ResolVI、GIMVI、Stereoscope、Tangram、Harreman）
- scanpy 风格的 scviva.tl/scviva.pl 下游分析与绘图接口
- 懒加载机制：重型可选依赖不随 import 提前加载
- 提供 pip 安装与可选 extras

## 适用场景

- 对空间转录组数据做细胞类型去卷积
- 将单细胞 RNA-seq 参考数据映射到空间坐标
- 推断空间数据中的代谢交换与细胞间通讯
- 对细胞分辨率空间数据进行噪声与偏差校正

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Consolidated spatial transcriptomics analysis toolkit based on scvi-tools.
> L5: Provides seven spatial transcriptomics models and tools as first-class citizens:

## 星数曲线

```mermaid
xychart-beta
    title "YosefLab/scviva-tools 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-05", "2026-12-24"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-25 17 → 2026-12-24 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8f9e795c0910` · [字段定义](../../DATASET.md)*
