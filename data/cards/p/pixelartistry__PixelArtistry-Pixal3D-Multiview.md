# pixelartistry/PixelArtistry-Pixal3D-Multiview

⭐ 54 · Batchfile · MIT · 推送 2026-11-27 · [GitHub](https://github.com/pixelartistry/PixelArtistry-Pixal3D-Multiview) · 个人维护

**本地 ComfyUI 工作流：一句话生成四视图转三 part3D 网格**

一个免费、本地运行的 ComfyUI 工作流 JSON 及配套模型下载脚本：先用 Qwen-Image 2.1 从提示词生成 T-pose 正视图，再由 Qwen-Image 2.1 Edit 绘制 4096×1024 的四视图转面图，切分并去背景后交给 Pixal3D Multiview 生成带纹理网格，最终导出 GLB。依赖最新版 ComfyUI 内置节点，无自定义节点；约 25 GB 模型磁盘占用，测试环境 VRAM 约 12 GB。附提示词公式与排障指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条提示词到四视图角色转面图再到纹理 3D 网格的完整流水线
- 仅依赖 ComfyUI 核心节点，无需自定义节点与付费 API
- 提供 Windows 模型批量下载脚本，自动跳过已有文件
- 附提示词公式与视图切分、种子锁定等排障说明

## 适用场景

- 为角色或道具生成可导出 GLB 的 3D 网格
- 从单一提示词生成角色四视图设定图
- 在本地 ComfyUI 环境中复现图像到 3D 的模板工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Free & local ComfyUI workflow that turns one prompt into a **4-view character sheet** (front / left / back / right) 
> L20: 4. **Pixal3D Multiview.** The four views go into Pixal3D as front / left / back / right (fixed 90° steps). It build
> L25: - **Latest ComfyUI.** Qwen-Image 2.1 and Pixal3D Multiview are core nodes. No custom nodes needed.

## 星数曲线

```mermaid
xychart-beta
    title "pixelartistry/PixelArtistry-Pixal3D-Multiview 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 32 --> 56
    line [34, 35, 41, 45, 47, 48, 49, 50, 51, 52, 54, 54]
```

2026-11-26 34 → 2026-12-25 54（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `18995871bd3c` · [字段定义](../../DATASET.md)*
