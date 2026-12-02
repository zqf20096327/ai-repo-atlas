# healthonrails/annolid

⭐ 60 · Python · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/healthonrails/annolid) · 组织维护

**给动物行为研究者：视频标注、分割追踪与行为分析桌面工具**

面向研究视频的动物标注与分析桌面应用，附带命令行工具。功能覆盖多边形/关键点/区域标注（LabelMe 兼容格式）、基于种子帧的实例分割与多动物追踪、DINOv3/TAPNext/CoWTracker 关键点传播、行为事件记录与时间预算导出，以及通过 annolid-run 训练/预测/评估的模型插件机制。安装采用一行式脚本，GUI 默认轻量配置，PyTorch、SAM3、YOLO 等大型运行时按需安装，并支持离线 wheelhouse 供实验室隔离机器使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标注、分割、多动物追踪、行为分析一体化桌面应用
- 模型插件经 annolid-run 统一执行训练/预测/评估
- 可选运行时按需安装，支持离线 wheelhouse 导出
- GUI 内置 Annolid Bot 提供多模态辅助与工具集成

## 适用场景

- 给小鼠交互视频标注一帧并追踪多个个体
- 记录行为事件并导出时间预算与区域指标
- 用预训练模型针对特定行为范式做少样本微调

## 场景标签

`目标检测` `微调` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: Annolid brings image and video annotation, instance segmentation, multi-animal tracking, keypoint tracking, and beh
> L26: |Track multiple animals|Use labeled seed frames with segmentation and tracking models, then review masks and identi
> L29: |Run reproducible model jobs|Train, predict, and evaluate through model plugins with `annolid-run`.|

## 星数曲线

```mermaid
xychart-beta
    title "healthonrails/annolid 星数(近 3 点)"
    x-axis ["2026-10-30", "2026-11-19", "2026-12-02"]
    y-axis "stars" 58 --> 61
    line [59, 60, 60]
```

2026-10-30 59 → 2026-12-02 60（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c5cfe5f102bd` · [字段定义](../../DATASET.md)*
