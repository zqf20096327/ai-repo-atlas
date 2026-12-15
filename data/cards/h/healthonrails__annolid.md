# healthonrails/annolid

⭐ 63 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/healthonrails/annolid) · 组织维护

**面向科研者的视频标注与多动物追踪行为分析桌面工具**

将图像/视频标注（多边形、框、关键点、区域）、实例分割、多动物追踪、关键点传播与行为分析整合为桌面应用及配套 CLI。从单帧标注出发生成追踪掩码与身份，提供 Timeline/Flags 事件记录与时间预算、区城指标导出；通过模型插件支持 train/predict/evaluate。安装采用一键脚本并按需加载 PyTorch、ONNX Runtime 等大型运行时，标注格式兼容 LabelMe JSON，需 Python 3.10+。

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

- 以单帧标注种子初始化实例分割追踪，支持掩码与身份复核
- DINOv3 / TAPNext ONNX / CoWTracker 关键点传播工作流
- 行为事件记录与时间预算、bout 计数、区域指标导出
- annolid-run 插件化模型训练/预测/评估，支持离线 wheelhouse 打包

## 适用场景

- 对实验动物视频标注并追踪多只动物的轨迹与身份
- 在区城（zone）内统计行为时间预算与事件次数
- 在离线/内网的实验室机器上批量安装与运行追踪模型
- 从标注数据训练自定义分割追踪模型并预测新视频

## 场景标签

`科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L9: > Annotate, segment, track, and analyze animals in research videos.
> L11: Annolid brings image and video annotation, instance segmentation, multi-animal tracking, keypoint tracking, and beh

## 星数曲线

```mermaid
xychart-beta
    title "healthonrails/annolid 星数(近 5 点)"
    x-axis ["2026-11-16", "2026-11-19", "2026-12-10", "2026-12-13", "2026-12-15"]
    y-axis "stars" 58 --> 64
    line [59, 60, 62, 63, 63]
```

2026-11-16 59 → 2026-12-15 63（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7669de514d24` · [字段定义](../../DATASET.md)*
