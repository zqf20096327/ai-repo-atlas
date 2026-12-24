# ausboss/ComfyUI-AusBoss

⭐ 195 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ausboss/ComfyUI-AusBoss) · [官网](https://registry.comfy.org/nodes/ausboss-nodes) · 个人维护

**为 ComfyUI 工作流提供图像/视频编辑与修复节点的自用扩展包**

作者为自己的 ComfyUI 工作流编写的自定义节点集合，持续更新。覆盖点击或按名称生成蒙版、拖拽手柄的裁剪/旋转/填充、保留原像素的 inpaint/outpaint（stitcher 回贴机制）、分块放大至指定百万像素、视频时间线裁剪、文件夹批量处理、LoRA 堆叠加载等。通过 ComfyUI-Manager 或 comfy CLI 安装，支持把工作流技能包接入 Claude Code、Codex、Cursor 等 agent。需依赖 ComfyUI 自带的 Pillow/NumPy/Torch/PyAV。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 点击或输入文本（如"the red jacket"）生成蒙版与抠图
- Edit Lock 与 Stitch Inpaint 保证未请求修改的区域保留原始像素
- 分块放大（Tiled Upscale）支持 SeedVR2、Kandinsky SR 及常规放大模型单次对比
- npx skills add 提供供 agent 学习的技能文件（SKILL.md）

## 适用场景

- 在 ComfyUI 中做局部重绘并保留原图其余像素
- 把照片旋转/填充后用 outpaint 模型补全画面
- 批量处理文件夹中的多张图片跑同一工作流
- 让 AI agent 帮助配置和运行这些视频工作流

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L2:  ComfyUI nodes for image and video work.
> L17: - **Mask by Touch:** click a thing on the picture and get its mask. Hover shows what a click would take, and **Fine
> L23: - **Upscale:** make a picture or a video larger and sharper with SeedVR2, Kandinsky SR or an upscale model, and com

## 星数曲线

```mermaid
xychart-beta
    title "ausboss/ComfyUI-AusBoss 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 147 --> 199
    line [151, 155, 156, 157, 158, 160, 161, 163, 164, 169, 170, 172, 173, 174, 175, 176, 177, 178, 182, 188, 191, 194, 195, 195]
```

2026-11-25 151 → 2026-12-24 195（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `7d4b6d21af74` · [字段定义](../../DATASET.md)*
