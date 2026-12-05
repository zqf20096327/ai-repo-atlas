# orthoseg/orthoseg

⭐ 52 · Python · GPL-3.0 · 推送 2026-11-21 · [GitHub](https://github.com/orthoseg/orthoseg) · [官网](https://orthoseg.readthedocs.io/) · 组织维护

**面向地理影像的神经网络分割训练与推理工具**

Python 包，用于训练神经网络对正射影像做语义分割，支持卫星、航拍、无人机等地理参考图像及历史地图、山体阴影等。工作流为：在 QGIS 中制作训练数据集、训练网络、对大区域执行分割并矢量化、再做融合简化等后处理。全部通过配置文件管理，无需编程，仅依赖 QGIS、keras 等开源软件。安装与使用说明在项目文档中给出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需编程，全部流程通过配置文件管理
- 支持卫星/航拍/无人机影像及历史地图、山体阴影等地理参考图像
- 四步工作流：建数据集→训练→分割矢量化→后处理
- 发布于 PyPI，附 DOI 与 CI/覆盖率状态

## 适用场景

- 从航拍或无人机影像中提取树木等目标的分割矢量
- 对历史地图或山体阴影做地物提取
- 用 QGIS 标注数据训练自己的分割模型

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L8: A python package that makes it (relatively) easy to segment orthophotos. Any type of
> L16: 2. train a neural network to segment orthophotos
> L20: Only open source software is needed, e.g. QGIS and keras.

## 星数曲线

```mermaid
xychart-beta
    title "orthoseg/orthoseg 星数(近 3 点)"
    x-axis ["2026-11-02", "2026-11-11", "2026-12-05"]
    y-axis "stars" 50 --> 53
    line [51, 52, 52]
```

2026-11-02 51 → 2026-12-05 52（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d37a2400cdb7` · [字段定义](../../DATASET.md)*
