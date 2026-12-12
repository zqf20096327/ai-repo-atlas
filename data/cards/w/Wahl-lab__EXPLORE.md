# Wahl-lab/EXPLORE

⭐ 10 · Python · 推送 2026-06-05 · [GitHub](https://github.com/Wahl-lab/EXPLORE) · 组织维护

**为神经科学研究者自动分析啮齿类物体识别实验视频的探索行为**

EXPLORE 是针对物体识别/位置测试的啮齿类探索行为自动分析工具：对俯拍视频用 CLIP (ViT-B/32) 分类帧，通过浏览器 GUI 交互式训练一个轻量逻辑回归头（几分钟内完成），再运行完整分析生成标注视频、探索时间 CSV、DI/RI 指标（逐对象对计算）与轨迹图。流程包括手绘边界框、ORB 特征匹配跨视频重定位、临近度标签校正等六步标签页，会话状态自动保存。提供 PyPI 安装，无需 GPU，CPU 即可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 CLIP (ViT-B/32) 帧分类与交互式逻辑回归头训练，无需 GPU
- 浏览器 GUI 六步工作流：建项目、画框、ORB 跨视频重定位、标签校正、分析、结果查看
- 输出探索时间/频率及逐对象对的 DI、RI 指标 CSV
- 生成 12 fps 标注视频与按时间着色的轨迹图

## 适用场景

- 物体识别/位置测试中自动量化啮齿类探索时间与偏好指标
- 替代人工逐帧评分，批量分析多段俯拍实验视频
- 训练好的分类头（~5 kB）可跨实验复用

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L4: *CLIP-based classification with an iterative labeling loop — no GPU required.*
> L13: EXPLORE analyzes rodent object exploration from overhead video recordings.
> L126: > Ibañez, V., Bohlen, L., Manuella, F. et al. EXPLORE: a novel deep learning-based analysis method for exploration

## 星数曲线

```mermaid
xychart-beta
    title "Wahl-lab/EXPLORE 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `1a26a4e7f662` · [字段定义](../../DATASET.md)*
