# nearmap/nmaipy

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/nearmap/nmaipy) · 组织维护

**从 Nearmap 航拍影像 API 提取建筑与 AI 特征的 Python 库**

面向需要使用 Nearmap AI 数据的开发者的 Python 库：通过 Feature API、RoofAge API、Damage Conflation API 批量提取建筑轮廓、植被、屋顶状况（RSI）、屋顶年龄预测与灾害损失评估等特征，支持 AOI 文件批量导出、3D 优先回退 2D、时间窗口与灾后（post-cat）数据包选择。需 Nearmap 账号的 API key，要求 Python 3.13+。适用国家限 au/us/nz/ca。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过简单 Python 调用从 Nearmap 航拍影像提取 AI 特征（建筑、植被、屋顶状况、损失评估）
- 屋顶年龄预测附带置信度、证据类型与所用影像时间线
- 支持 mesh block/census block 等面状 AOI 批量导出与变化检测
- 灾害响应场景的 FEMA 5 级损失分级与多日期损失融合 API

## 适用场景

- 灾后批量评估区域内建筑损失等级
- 保险核保与房产估值中获取屋顶年龄与状况数据
- 按行政区划面批量导出 AI 特征并与人口统计数据合并分析
- 野火风险与可防御空间分析

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: Extract building footprints, vegetation, damage assessments, roof condition, and other AI features from Nearmap's ae
> L14: pip install nmaipy
> L31: The repository ships with a 10-property smoke-test script (`run_10_test.py`) that extracts building features and ro

## 星数曲线

```mermaid
xychart-beta
    title "nearmap/nmaipy 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-23"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-25 21 → 2026-12-23 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9c8fe0066fc3` · [字段定义](../../DATASET.md)*
