# ausboss/ComfyUI-AusBoss

⭐ 206 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ausboss/ComfyUI-AusBoss) · [官网](https://registry.comfy.org/nodes/ausboss-nodes) · 个人维护

**面向 ComfyUI 的图像/视频工作流自定义节点包**

作者为自己 ComfyUI 工作流制作的节点集合，覆盖图像与视频处理：点击或按名称生成蒙版、拖拽手柄完成裁剪/旋转/填充、局部重绘与外绘并保留原始像素、分块放大、视频时间线裁剪、文件夹批量处理、布局框、LoRA 堆叠加载器及工作流书签与开关等。通过 ComfyUI-Manager、comfy 命令行或 git clone 安装，依赖 ComfyUI 自带的 Pillow/NumPy/Torch/PyAV，模型权重不自动下载。另提供 SKILL.md 供 AI agent 学习其视频工作流。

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

- Mask by Touch 点击取蒙版、Mask by Name 按文本描述取蒙版与抠图
- Stitch Inpaint 将未被要求修改的区域还原为原始像素
- 支持 SeedVR2、Kandinsky SR 及放大模型的图像/视频 Upscale 与分块放大
- 提供 npx skills add 安装的 agent 技能文件，供 Claude Code/Codex/Cursor 学习视频工作流

## 适用场景

- 为 ComfyUI 工作流添加蒙版、裁剪、局部重绘等图像编辑节点
- 对图片和视频做放大与分块超分辨率处理
- 批量对文件夹中勾选的图片运行同一工作流
- 让本地 AI agent 学习并代为配置视频工作流

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L2:  ComfyUI nodes for image and video work.
> L17: - **Mask by Touch:** click a thing on the picture and get its mask. Hover shows what a click would take, and **Fine
> L53: The pack uses the Pillow, NumPy, Torch and PyAV that come with ComfyUI. Each example lists the models it needs on i

## 星数曲线

```mermaid
xychart-beta
    title "ausboss/ComfyUI-AusBoss 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 156 --> 210
    line [160, 161, 163, 164, 169, 170, 172, 173, 174, 175, 176, 177, 178, 182, 188, 191, 194, 195, 197, 198, 205, 206, 206]
```

2026-12-03 160 → 2027-01-02 206（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `95a21eee5dd4` · [字段定义](../../DATASET.md)*
