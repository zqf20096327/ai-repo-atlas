# drrezapiri/PiriView

⭐ 3 · Python · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/drrezapiri/PiriView) · 个人维护

**医学影像研究平台：可视化、分割、定量分析与 AI 训练**

基于 Python 与 PySide6 的开源医学影像研究平台，覆盖 DICOM/NIfTI 读取与配准、标注与阈值/种子分割、ROI 定量测量、3D 渲染导出、血管 CPR 重建、肺灌注分析及批量队列统计。AI 部分提供独立引擎配置、nnU-Net 模型训练与评估、版本化预测工作流，但不附带训练权重，需自备环境。当前版本 0.1.0 仅支持从源码安装，Windows x64 独立安装包尚在计划中；明确声明未经验证不可用于临床诊断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 DICOM 与 NIfTI 读取、多视图同步与融合对齐检查
- 标注、阈值、种子生长等分割方式与标签图交换
- 血管 CPR（拉直/拉伸/投影）与肺灌注融合分析工作区
- AI Experiment 内完成 nnU-Net 数据集划分、训练与留出评估

## 适用场景

- 对 DICOM/NIfTI 影像做分割、测量与队列间定量比较
- 训练或导入 nnU-Net 模型并运行版本化预测流程
- 批量复核多病例分割结果并导出 Excel/CSV 统计表
- 教学场景下按合成数据集练习影像测量与分割流程

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: PiriView is an open-source medical imaging platform for image visualization, segmentation, quantitative analysis, sp
> L30: |AI research|Configure independent engines, train and evaluate nnU-Net models, import or export packages and run ve
> L70: Use **AI Engines** to qualify a separate CPU or compatible GPU environment. In **AI Experiment**, review the datase

## 星数曲线

```mermaid
xychart-beta
    title "drrezapiri/PiriView 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7f6dd9bf2efc` · [字段定义](../../DATASET.md)*
