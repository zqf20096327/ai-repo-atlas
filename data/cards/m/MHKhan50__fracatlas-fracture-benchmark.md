# MHKhan50/fracatlas-fracture-benchmark

⭐ 10 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/MHKhan50/fracatlas-fracture-benchmark) · 个人维护

**面向研究者的 FracAtlas X 光骨折分类与定位基准**

在 FracAtlas 数据集（4,083 张肌骨骼 X 光）固定划分上，比较小型 CNN、ConvNeXt-Tiny、DINOv2（冻结/微调）与 YOLO11s 检测器，每种细分类模型跑三个随机种子，报告 AUROC/AUPRC 自助法区间、温度缩放校准、按置信度弃权转诊率及分部位表现。数据不从仓库分发，由 CLI 从 Figshare 下载；提供 ONNX 导出与静态浏览器演示，仅限研究用途、非医疗器械。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三类细分类模型各三个种子加 YOLO 检测器，统一固定划分对比
- 温度缩放校准与置信度弃权转诊分析（覆盖率-灵敏度曲线）
- 按身体部位（手/腿/髋/肩）报告灵敏度与漏检分布
- 提供 ONNX 导出模型与静态浏览器应用

## 适用场景

- 复现骨折 X 光分类基准实验
- 评估预训练骨干与自监督特征在医学影像上的表现
- 研究模型校准与弃权转诊策略

## 场景标签

`模型评测` `目标检测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Fracture classification, localisation, calibration and abstention on musculoskeletal X-rays: a small CNN, ConvNeXt
> L7: > **Research use only. Not a medical device.** Outputs are model scores against dataset labels. They are not diagnos

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/fracatlas-fracture-benchmark 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 6 --> 11
    line [7, 9, 10, 10]
```

2026-12-26 7 → 2027-01-02 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `12352e746f22` · [字段定义](../../DATASET.md)*
