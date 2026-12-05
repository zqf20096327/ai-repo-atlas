# ausboss/ComfyUI-AusBoss

⭐ 161 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ausboss/ComfyUI-AusBoss) · [官网](https://registry.comfy.org/nodes/ausboss-nodes) · 个人维护

**为 ComfyUI 补充图像与视频编辑节点的自用扩展包**

作者为自己 ComfyUI 工作流编写的自定义节点集合，覆盖点击或按名称生成蒙版、拖拽手柄完成裁剪/旋转/填充、修补与外绘后保留原始像素、分块放大到指定百万像素、视频时间线裁剪、文件夹批量处理、排版框与 LoRA 堆叠加载等。节点随 ComfyUI 自带的 Pillow/NumPy/Torch/PyAV 运行，模型权重需按示例自行放置，包本身不下载权重。提供 agent 技能文件供编码代理学习其视频工作流。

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

- 点击取蒙版与按名称（如“the red jacket”）取蒙版及抠图
- Edit Lock 与 Stitch Inpaint 机制保留未请求改动区域的原始像素
- Tiled Upscale 按百万像素目标分块重绘并缝合
- 通过 npx skills 提供供 Claude Code/Codex/Cursor 等读取的技能文件

## 适用场景

- 为图像修补/外绘流程准备画布并把原图缝合回去
- 把大量图片按同一工作流批量处理
- 在时间线上裁剪视频并改变画幅比例
- 让编码代理帮助搭建和运行这些工作流

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L2:  ComfyUI nodes for image and video work.
> L12: I made these nodes for my own ComfyUI workflows, mostly because I wanted features I couldn't find in other packs. I
> L20: - **Stitch Inpaint:** after an inpaint or outpaint, everything you didn't ask to change is your original pixels aga

## 星数曲线

```mermaid
xychart-beta
    title "ausboss/ComfyUI-AusBoss 星数(近 22 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 78 --> 168
    line [111, 85, 120, 125, 126, 129, 130, 133, 134, 136, 139, 142, 147, 150, 151, 155, 156, 157, 158, 160, 161, 161]
```

2026-11-02 111 → 2026-12-05 161（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `2486ab0856dc` · [字段定义](../../DATASET.md)*
