# ausboss/ComfyUI-AusBoss

⭐ 197 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ausboss/ComfyUI-AusBoss) · [官网](https://registry.comfy.org/nodes/ausboss-nodes) · 个人维护

**面向 ComfyUI 图像/视频工作流的节点扩展包**

作者为自己工作流编写的 ComfyUI 自定义节点集合，持续新增。功能覆盖：点击或按名称生成遮罩、拖拽手柄做裁剪/旋转/填充、修补与外绘后还原原始像素、分块放大到指定百万像素、视频时间线裁剪、文件夹批量处理、版式框、LoRA 栈及工作流书签/开关等工具。通过 ComfyUI-Manager 或命令行安装，依赖 ComfyUI 自带的 Pillow/NumPy/Torch/PyAV，模型权重不自动下载，示例工作流发布在 Civitai/Discord。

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

- Mask by Touch/Name：点击或文字描述生成物体遮罩
- Stitch Inpaint：修补后未指定区域还原原始像素
- Tiled Upscale：分块放大至目标百万像素，可选 SeedVR2/Kandinsky SR
- 支持 AI agent 读取 SKILL.md 学习视频工作流用法

## 适用场景

- 为 ComfyUI 工作流添加遮罩与修补能力
- 图片批量放大与视频帧处理
- 用 agent 辅助搭建和运行视频工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L2:  ComfyUI nodes for image and video work.
> L15: Most of them are for image and video work. ComfyUI's core nodes already cover the basics, like seeds, sizes and pro
> L40: In **ComfyUI-Manager**, open the Custom Nodes Manager, search for **AusBoss** and install it. From the command line

## 星数曲线

```mermaid
xychart-beta
    title "ausboss/ComfyUI-AusBoss 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 151 --> 201
    line [155, 156, 157, 158, 160, 161, 163, 164, 169, 170, 172, 173, 174, 175, 176, 177, 178, 182, 188, 191, 194, 195, 197]
```

2026-11-26 155 → 2026-12-25 197（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `6f4a6bad641f` · [字段定义](../../DATASET.md)*
