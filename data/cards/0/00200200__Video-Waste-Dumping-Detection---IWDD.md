# 00200200/Video-Waste-Dumping-Detection---IWDD

⭐ 53 · Jupyter Notebook · 推送 2026-10-28 · [GitHub](https://github.com/00200200/Video-Waste-Dumping-Detection---IWDD) · 个人维护

**针对 IWDD 竞赛的视频非法倾倒垃圾检测训练与推理代码**

面向 IWDD 竞赛的研究代码：基于 VideoMAE 与 X-CLIP 做视频微调，含滑窗视频预处理，并用 YOLO 检测器在输入帧上绘制物体边界框；提供单模型与集成推理脚本。训练需自备 MP4 视频与 JSON 标注及 YOLO 权重，数据集与训练权重不随仓库提供；README 明确列出实现限制：数据划分硬编码、推理脚本存在待修复的代码问题。使用 uv 管理依赖，支持 CSV/TensorBoard 日志与 checkpoint 恢复训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 videomae_ssv2、videomae_kinetics、xclip 等模型配置键微调
- YOLO 检测器在输入帧上绘制物体边界框
- 滑窗视频预处理与单模型/集成推理脚本
- CSVLogger 训练指标输出，可切换 TensorBoard

## 适用场景

- 参加 IWDD 非法倾倒检测竞赛的训练与实验
- 基于自有标注视频微调 VideoMAE/X-CLIP 视频分类模型
- 在监控视频片段上检测倾倒垃圾行为并标注物体框

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L3: Research code for the IWDD contest. It includes VideoMAE and X-CLIP fine-tuning, sliding-window video preprocessing,
> L25: - MP4 videos in `data/raw/videos/` and matching `<video_stem>.json` annotations in `data/raw/labels/`. The loader r

## 星数曲线

```mermaid
xychart-beta
    title "00200200/Video-Waste-Dumping-Detection---IWDD 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-21", "2026-12-09"]
    y-axis "stars" 51 --> 54
    line [52, 53, 53]
```

2026-11-10 52 → 2026-12-09 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `eb85b9a1fe9d` · [字段定义](../../DATASET.md)*
