# Carasibana/ComfyUI-H3-FaceRefine

⭐ 691 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Carasibana/ComfyUI-H3-FaceRefine) · 个人维护

**修复 MiniMax H3 视频中远距小脸画质的 ComfyUI 节点包**

一组 ComfyUI 自定义节点：逐帧检测并跟踪人脸，将小脸裁剪放大至画布后交由 MiniMax H3 重新生成，再合成回原视频。参考 Impact Pack 的 FaceDetailer 从静态图改造成视频流程；1.1.2 修复跟踪丢失后跳到他人面部的问题，1.1.0 新增一次性完成人脸与硬切检测的加载节点、九种主体选择模式，并依赖 PySceneDetect（可选，缺失时按单镜头处理）。安装需 git clone 进 ComfyUI/custom_nodes，自备人脸检测模型。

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

- 逐帧人脸跟踪、裁剪、H3 重生成与合成回原视频的完整流水线
- 九种主体人脸选择模式（largest_face/closest_to_xy/detector_score 等）
- 硬切检测使平滑、插值与合成按镜头分段运行（PySceneDetect）
- 跟踪丢失时插值裁剪并淡出合成，保留原始像素

## 适用场景

- 修复 H3 生成的远景人物小脸画质
- 对含多人或镜头切换的视频保持人脸跟踪连续性
- 动漫素材换用动漫人脸检测模型做同一流程

## 场景标签

`人脸识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **A ComfyUI custom node set to refine and improve the quality of small faces in MiniMax H3 video.**
> L7: detect the face on every frame, crop to it so it fills a canvas, let H3 re-generate it, and
> L121: git clone https://github.com/Carasibana/ComfyUI-H3-FaceRefine.git

## 星数曲线

```mermaid
xychart-beta
    title "Carasibana/ComfyUI-H3-FaceRefine 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 613 --> 698
    line [620, 636, 637, 639, 644, 648, 649, 652, 653, 655, 656, 657, 660, 665, 670, 675, 676, 683, 684, 685, 687, 690, 691]
```

2026-11-20 620 → 2026-12-19 691（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `1ac31d4e48bd` · [字段定义](../../DATASET.md)*
