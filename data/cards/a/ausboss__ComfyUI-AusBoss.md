# ausboss/ComfyUI-AusBoss

⭐ 178 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ausboss/ComfyUI-AusBoss) · [官网](https://registry.comfy.org/nodes/ausboss-nodes) · 个人维护

**面向图像与视频 ComfyUI 工作流的作者自用节点包**

作者为自己 ComfyUI 工作流编写的自定义节点集合，持续更新。覆盖交互式遮罩（点击或按名称）、拖拽手柄的裁剪/旋转/填充、修复与外绘后用 stitcher 保留原始像素、分块放大、视频剪辑时间线、文件夹批处理、布局框与 LoRA 栈等。依赖 ComfyUI 自带的 Pillow、NumPy、Torch、PyAV，不自动下载权重；通过 ComfyUI-Manager、comfy CLI 或 git clone 安装，并提供 skill 文件供 AI agent 学习其视频工作流。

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

- Mask by Touch 点击取掩码，Mask by Name 按文字描述取掩码
- 裁剪/旋转/填充输出 stitcher，配合 Stitch Inpaint 恢复未被修改的原始像素
- Upscale 节点支持 SeedVR2、Kandinsky SR 与放大模型，一次运行中多方案对比
- npx skills add 提供 SKILL.md，供 Claude Code/Codex/Cursor 等 agent 学习使用

## 适用场景

- 为局部重绘和外绘工作流准备画布并保留原图像素
- 批量勾选文件夹中的图片跑同一工作流
- 在节点内比较多个放大模型的效果后选用
- 让 AI agent 按文档帮自己配置和运行视频工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L2:  ComfyUI nodes for image and video work.
> L12: I made these nodes for my own ComfyUI workflows, mostly because I wanted features I couldn't find in other packs. I
> L22: - **Upscale:** make a picture or a video larger and sharper with SeedVR2, Kandinsky SR or an upscale model, and com

## 星数曲线

```mermaid
xychart-beta
    title "ausboss/ComfyUI-AusBoss 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 130 --> 181
    line [134, 136, 139, 142, 147, 150, 151, 155, 156, 157, 158, 160, 161, 163, 164, 169, 170, 172, 173, 174, 175, 176, 177]
```

2026-11-18 134 → 2026-12-17 177（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `852812875300` · [字段定义](../../DATASET.md)*
