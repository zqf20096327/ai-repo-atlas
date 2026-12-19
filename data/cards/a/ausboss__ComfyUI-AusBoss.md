# ausboss/ComfyUI-AusBoss

⭐ 188 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ausboss/ComfyUI-AusBoss) · [官网](https://registry.comfy.org/nodes/ausboss-nodes) · 个人维护

**ComfyUI 图像与视频自定义节点包：点选/文字打码、扩图修补与放大**

作者为自己 ComfyUI 工作流编写的自定义节点集合，持续更新。图像侧提供点击或按名称生成蒙版、拖拽手柄完成裁剪/旋转/填充、Stitch Inpaint 保留原始像素的修补与外扩、分块放大、文件夹批量处理、A/B 对比与 LoRA 堆叠加载；视频侧提供时间线裁剪、变换与帧率调整。节点通过 ComfyUI-Manager 或 git clone 安装，依赖 ComfyUI 自带的 Pillow/NumPy/Torch/PyAV，不自行下载权重，并附带 agent 技能文件供 Claude Code 等编码代理学习使用其工作流。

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

- Mask by Touch 点击取蒙版、Mask by Name 文字描述取蒙版与抠图
- Stitch Inpaint：修补/外扩后未要求修改的像素恢复为原图
- SeedVR2、Kandinsky SR 或放大模型可一次运行内对比输出
- 提供 npx skills add 安装的 agent 技能文件与示例工作流

## 适用场景

- 为局部重绘快速生成物体蒙版并保留原图其余部分
- 把照片旋转、填充到新比例后外扩补全背景
- 批量对文件夹里的图片运行同一工作流
- 让编码代理读取技能文件后帮忙搭建视频工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L2:  ComfyUI nodes for image and video work.
> L13: I made these nodes for my own ComfyUI workflows, mostly because I wanted features I couldn't find in other packs. I
> L39: In **ComfyUI-Manager**, open the Custom Nodes Manager, search for **AusBoss** and install it. From the command line

## 星数曲线

```mermaid
xychart-beta
    title "ausboss/ComfyUI-AusBoss 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 135 --> 186
    line [139, 142, 147, 150, 151, 155, 156, 157, 158, 160, 161, 163, 164, 169, 170, 172, 173, 174, 175, 176, 177, 178, 182]
```

2026-11-20 139 → 2026-12-19 182（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `50d0685f03cb` · [字段定义](../../DATASET.md)*
