# ausboss/ComfyUI-AusBoss

⭐ 195 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ausboss/ComfyUI-AusBoss) · [官网](https://registry.comfy.org/nodes/ausboss-nodes) · 个人维护

**个人制 ComfyUI 自定义节点包：图像/视频编辑工作流节点集**

作者为自己 ComfyUI 工作流制作的自定义节点集合，覆盖点选或文字描述生成掩码、拖柄裁剪旋转补边、保留原始像素的 inpaint/outpaint 拼回、分块放大、视频时间线裁剪、文件夹批处理、LoRA 堆叠加载等。通过 ComfyUI-Manager、comfy CLI 或 git clone 安装，复用 ComfyUI 自带的 Pillow/NumPy/Torch/PyAV，模型权重需手动放置，包不自动下载。另提供 skill 文件供 AI agent 学习其工作流用法。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 点选或文字描述生成物体掩码（Mask by Touch / Mask by Name）
- Edit Lock 与 Stitch Inpaint：仅改动指定内容，其余保留原始像素
- SeedVR2/Kandinsky SR/放大模型可选的超分，支持分块放大与视频帧
- npx skills add 提供 agent 可读的工作流技能文件

## 适用场景

- 在 ComfyUI 中做 inpaint/outpaint 且不破坏原图像素
- 批量对文件夹图片运行同一工作流
- 放大图片或视频到设定的百万像素规模
- 让 Claude Code 等 agent 协助搭建和运行视频工作流

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L2:  ComfyUI nodes for image and video work.
> L13: I made these nodes for my own ComfyUI workflows, mostly because I wanted features I couldn't find in other packs. I
> L40: In **ComfyUI-Manager**, open the Custom Nodes Manager, search for **AusBoss** and install it. From the command line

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `4ea008bc2f24` · [字段定义](../../DATASET.md)*
