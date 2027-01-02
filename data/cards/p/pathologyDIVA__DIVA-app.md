# pathologyDIVA/DIVA-app

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/pathologyDIVA/DIVA-app) · 个人维护

**病理研究者的全切片图像查看分析工具：免代码训练 AI 模型**

面向病理学家与研究人员的 Windows 桌面应用，用于全切片病理图像的查看、标注、测量与 AI 分析。支持多种扫描仪格式（Aperio/Hamamatsu/Leica 等，仅明场），内置组织与细胞检测，可在标注上训练组织分割、像素级分割与细胞分型模型，基于 AI 嵌入实现相似组织检索、聚类与 MIL 全切片分类，支持连续切片对齐与批量定量输出 CSV。全部在本地运行、无云端依赖；可选内置助手需自选服务商。与 QuPath 双向同步标注。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免代码训练组织分割、像素级分割与细胞分型模型
- AI 嵌入驱动的相似组织检索、聚类与 MIL 全切片分类
- 连续切片对齐与批量定量（面积、细胞密度、距离带）
- 本地运行，无账户无遥测，数据保存在本地

## 适用场景

- 在 H&E 和 IHC 切片上标注并训练自己的组织/细胞模型
- 一键查找与示例相似的病变组织
- 对多张切片批量定量并导出 CSV 统计表
- 对齐不同染色的连续切片并在其间复制标注

## 场景标签

`目标检测` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L21: - **Train your own models** on your annotations: tissue areas, pixel-level segmentation and cell types. DIVA checks
> L23: - **Explore tissue with AI embeddings:** color maps, clustering, finding similar tissue with one click, and classif
> L6: annotate and measure tissue, and train your own AI models. It all runs on your own computer, with no coding and no c

## 星数曲线

```mermaid
xychart-beta
    title "pathologyDIVA/DIVA-app 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 20
    line [10, 19, 19]
```

2026-12-31 10 → 2027-01-02 19（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `fab930f4ac07` · [字段定义](../../DATASET.md)*
