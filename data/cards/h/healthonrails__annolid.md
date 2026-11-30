# healthonrails/annolid

⭐ 60 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/healthonrails/annolid) · 组织维护

**科研视频的动物标注、分割跟踪与行为分析桌面应用**

面向研究视频的桌面应用与配套命令行工具：提供多边形/框/关键点/区域标注（保存 LabelMe 兼容格式），从单帧种子标注驱动实例分割与多动物跟踪，支持 DINOv3、TAPNext ONNX、CoWTracker 等关键点传播流程，并用 Timeline/Flags 记录行为事件、导出时间预算与区域指标。通过 `annolid-run` 插件体系运行训练/预测/评估任务。默认 GUI 精简安装，PyTorch、ONNX Runtime、SAM3 等大型运行时按需安装；GPU 等硬件要求取决于所选模型后端。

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

- 从一帧种子标注进行分割与多动物跟踪，10 分钟即可跑通示例流程
- 关键点传播支持 DINOv3、TAPNext ONNX、CoWTracker 多种工作流
- 插件式模型任务：`annolid-run` 统一执行 train/predict/evaluate
- GUI 内置 Annolid Bot 多模态助手与可选 MCP 工具集成

## 适用场景

- 标注小鼠行为实验视频并跟踪多只动物的身份
- 用时间预算和区域指标量化动物行为
- 训练自定义分割模型并对新录像批量预测

## 场景标签

`科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L11: Annolid brings image and video annotation, instance segmentation, multi-animal tracking, keypoint tracking, and beh
> L26: |Track multiple animals|Use labeled seed frames with segmentation and tracking models, then review masks and identi
> L37: The one-line installer sets up a source checkout and an isolated environment. Its default `gui` profile installs a 

## 星数曲线

```mermaid
xychart-beta
    title "healthonrails/annolid 星数(近 3 点)"
    x-axis ["2026-10-28", "2026-11-19", "2026-11-30"]
    y-axis "stars" 58 --> 61
    line [59, 60, 60]
```

2026-10-28 59 → 2026-11-30 60（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bebbe256880c` · [字段定义](../../DATASET.md)*
