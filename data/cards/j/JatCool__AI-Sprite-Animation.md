# JatCool/AI-Sprite-Animation

⭐ 12 · C# · MIT · 推送 2026-10-15 · [GitHub](https://github.com/JatCool/AI-Sprite-Animation) · 个人维护

**Unity 插件：从单张像素图生成精灵动画帧与 AnimationClip**

在 Unity 编辑器内对单张像素画侧视人形精灵生成 Idle/Walk/Run/Attack 等动画。默认 Rig 方法用骨骼层级移动原始像素，输出像素精确、保持调色板与硬边缘的帧和 AnimationClip；另提供两个可选 AI 方法（AI Pose + Rig 生成动作、AI Redraw 重绘帧），通过本地 ComfyUI 在自有 GPU 上运行。提供 Sprite Rig Editor、批处理模式与 Claude Code 集成 skill；默认方法无需 GPU 与模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rig 方法像素精确：输出只含源图存在的颜色，硬 0/255 透明度，约 1 秒生成
- AI Pose + Rig 仅生成动作（保存为可复用 pose asset），渲染仍用原始像素
- AI Redraw 经 ComfyUI（AnimateDiff + IPAdapter + OpenPose ControlNet）重绘帧
- 附带 Claude Code skill：查找精灵、运行 Rig 方法、验证结果并迭代

## 适用场景

- 在 Unity 项目中为像素风角色批量生成 Idle/Walk/Attack 等动画
- 不重绘像素的前提下让单个精灵图产生骨骼动画
- 用 Claude Code 以自然语言驱动动画生成与调整

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L4: `AnimationClip` that show **the same character**, with its own palette, hard edges and transparency, and **no pixel 
> L16: No cloud service, no account, no models in this repository: the default method needs nothing but Unity, and the opt
> L75: |**Rig (Recommended for Pixel Art)**, default|The sprite's own pixels are assigned to parts (head, hair, body, both

## 星数曲线

```mermaid
xychart-beta
    title "JatCool/AI-Sprite-Animation 星数(近 9 点)"
    x-axis ["2026-10-25", "2026-10-27", "2026-11-02", "2026-11-06", "2026-11-08", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 13
    line [3, 4, 5, 3, 6, 10, 11, 12, 12]
```

2026-10-25 3 → 2026-12-11 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5e60c1277158` · [字段定义](../../DATASET.md)*
