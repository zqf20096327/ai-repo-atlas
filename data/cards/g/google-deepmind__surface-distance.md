# google-deepmind/surface-distance

⭐ 605 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/google-deepmind/surface-distance) · 组织维护

**医学影像分割的表面距离评估指标库**

Google DeepMind 发布的 Python 库，用于计算图像分割任务的表面距离类性能指标：平均表面距离、Hausdorff 距离、Surface overlap、Surface Dice 与 Volumetric Dice 五种指标。以带面积的表面元素表示分割表面，提供更一致的表面度量近似，用于将分割结果与 ground truth 进行对比评估。通过 git clone 后 pip 安装，用法示例见 surface_distance_test.py。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计算五种分割评估指标（平均表面距离/Hausdorff/overlap/Surface Dice/Volumetric Dice）
- 基于带面积的表面元素做表面度量近似
- pip 安装，附带用法示例文件

## 适用场景

- 评估医学影像分割结果与 ground truth 的表面贴合程度
- 在分割模型对比实验中补充 Dice 之外的表面距离指标

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: This library computes the following performance metrics for segmentation:
> L18: First clone the repo, then install the dependencies and `surface-distance`

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/surface-distance 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-31", "2027-01-02"]
    y-axis "stars" 604 --> 607
    line [605, 606, 605, 605]
```

2026-12-10 605 → 2027-01-02 605（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `c8975151fd64` · [字段定义](../../DATASET.md)*
