# IsoNet-cryoET/spIsoNet

⭐ 39 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/IsoNet-cryoET/spIsoNet) · [官网](https://www.nature.com/articles/s41592-024-02505-1) · 组织维护

**校正 cryoEM 优势取向问题的自监督深度学习工具**

spIsoNet 面向冷冻电镜单颗粒分析与亚断层平均，用自监督深度学习校正颗粒优势取向问题：从原始数据的傅里叶空间中恢复来自采样充分取向的缺失信息，无需显式输入-输出对进行训练。安装依赖 conda 环境及 CUDA 与 PyTorch；错位校正功能需配置 RELION_EXTERNAL_RECONSTRUCT_EXECUTABLE 环境变量，配合 RELION 使用。面向 cryoET 缺失楔校正另有 IsoNet 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自监督学习从原始数据提取监督信号，无需输入-输出标注对
- 支持单颗粒分析与亚断层平均两类任务
- 提供错位校正，通过 RELION 外部重构可执行程序接入
- 官方提供教程文档与 Google 讨论组

## 适用场景

- 冷冻电镜单颗粒分析中校正优势取向导致的信息缺失
- 亚断层平均流程中的取向校正
- 配合 RELION 做错位校正

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: Single Particle spIsoNet (spIsoNet) is designed to correct for the preferred orientation problem in cryoEM by self-s
> L11: spIsoNet is designed for single particle analysis and subtomogram averaging. For the correcting missing wedge in cr
> L24: We suggest using anaconda environment to manage the spIsoNet package.

## 星数曲线

```mermaid
xychart-beta
    title "IsoNet-cryoET/spIsoNet 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-06 39 → 2026-12-06 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `37076bf3dbb2` · [字段定义](../../DATASET.md)*
