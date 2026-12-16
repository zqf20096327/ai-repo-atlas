# ausboss/ComfyUI-AusBoss

⭐ 176 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ausboss/ComfyUI-AusBoss) · [官网](https://registry.comfy.org/nodes/ausboss-nodes) · 个人维护

**为 ComfyUI 用户提供图像视频编辑节点的自定义节点包**

作者为自己的 ComfyUI 工作流编写的自定义节点集合，覆盖图像与视频处理：点击或按名称生成蒙版、拖拽手柄做裁剪/旋转/填充、局部重绘与外绘后通过 Stitch Inpaint 保留原始像素、分块放大（SeedVR2/Kandinsky SR/放大模型）、视频时间线裁剪、文件夹批量处理、LoRA 堆叠加载等。通过 ComfyUI-Manager、comfy CLI 或 git clone 安装，依赖 ComfyUI 自带的 Pillow/NumPy/Torch/PyAV，模型权重需自行放置，包本身不下载权重。另提供 skills 文件供 AI agent 学习使用这些工作流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Mask by Touch 点击取蒙版、Mask by Name 按文本描述取蒙版
- Stitch Inpaint 将重绘/外绘区域以外的部分还原为原始像素
- 一次运行内对比多个放大模型（SeedVR2、Kandinsky SR、放大模型）
- 提供 skills/SKILL.md 供 Claude Code、Codex、Cursor 等 agent 学习视频工作流

## 适用场景

- 在 ComfyUI 里做局部重绘和外绘且保留原图像素
- 把照片旋转、填充到新比例后一次完成外绘
- 批量为文件夹里的多张图片跑同一工作流
- 让 AI agent 帮忙配置和运行这些视频工作流

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L2:  ComfyUI nodes for image and video work.
> L12: I made these nodes for my own ComfyUI workflows, mostly because I wanted features I couldn't find in other packs. I
> L34: In **ComfyUI-Manager**, open the Custom Nodes Manager, search for **AusBoss** and install it. From the command line

## 星数曲线

```mermaid
xychart-beta
    title "ausboss/ComfyUI-AusBoss 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 129 --> 180
    line [133, 134, 136, 139, 142, 147, 150, 151, 155, 156, 157, 158, 160, 161, 163, 164, 169, 170, 172, 173, 174, 175, 176]
```

2026-11-17 133 → 2026-12-16 176（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `4f2c6c8d26b2` · [字段定义](../../DATASET.md)*
