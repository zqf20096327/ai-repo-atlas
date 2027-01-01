# healthonrails/annolid

⭐ 65 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/healthonrails/annolid) · 组织维护

**多动物行为标注与追踪的桌面工作台**

Annolid 是一个在单一工作区内完成动物行为研究流程的平台：桌面标注 GUI（多边形、关键点、区域绘制）配合 CLI，支持从单帧标注出发做掩码传播、14 关键点姿态估计、身份交换审计与修复、行为图谱（ethogram）量化，并导出 HTML5/SVG 统计报告。还提供离线 3D 动物数字孪生（Three.js/MuJoCo）与可选的多模态助手 Annolid Bot。默认轻量安装，重型运行时按需获取；部分后端有独立硬件要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单帧标注传播掩码与关键点，配合 Track QC、Bidirectional Cutie 审计身份交换
- 行为图谱评分与自包含 HTML5/SVG/Excel 报告导出
- 互操作导入/导出 DeepLabCut、SLEAP、NWB (ndx-pose) 等格式
- 离线 Three.js + MuJoCo 的 Mouse/Rat/Drosophila 数字孪生与 Sim-to-Real 数据合成

## 适用场景

- 标注并追踪笼养小鼠等多动物视频中的个体与身体部位
- 量化行为时间预算、个体间距离、区域轨迹并生成可发表报告
- 把已有 DeepLabCut/SLEAP 数据转入统一工作流
- 用合成数据预训练再做真实视频微调

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L16: Annolid combines a fast desktop annotation GUI (`annolid`), a composable CLI (`annolid-run`), multi-animal segmenta
> L41: |**Track multiple animals & audit IDs**|Propagate seed frames with **Cutie**, **SAM3**, or **YOLO/YOLOE**; isolate 
> L42: |**Estimate pose & interoperate**|Train and deploy **FastPose** (PyTorch, ONNX, INT8), track sparse keypoints with 

## 星数曲线

```mermaid
xychart-beta
    title "healthonrails/annolid 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-13", "2026-12-22", "2026-12-23", "2027-01-01"]
    y-axis "stars" 59 --> 66
    line [60, 62, 63, 64, 65, 65]
```

2026-12-02 60 → 2027-01-01 65（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `101a634f8069` · [字段定义](../../DATASET.md)*
