# Well-Made/ComfyUI-SHARP-Gaussian-Stereo

⭐ 26 · JavaScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Well-Made/ComfyUI-SHARP-Gaussian-Stereo) · 个人维护

**ComfyUI 节点：单图生成 3D 高斯泼溅并立体预览**

独立 ComfyUI 自定义节点包，调用 Apple SHARP 单图视图合成模型，从一张照片生成 3D Gaussian Splat，也可直接预览已有 SPLAT 输入或 PLY/SPLAT/KSPLAT/SPZ 文件而不运行模型。内置交互式立体/单目查看器，支持相机模式、splat 尺寸、感知深度、Dolly Zoom 等控制，可导出 PLY/SPZ/KSPLAT，并输出原生 IMAGE 与 SPLAT。运行需已安装的 CUDA GPU 版 ComfyUI，checkpoint 约 2.7 GB 首次使用时自动下载；批量处理限制为每次 1 张。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 调用 Apple SHARP 模型从单张图像生成 3D Gaussian Splat
- 独立实现，不依赖 ComfyUI-Sharp、ComfyUI-GeometryPack 等包
- 交互式立体查看器：Parallel/Toe-in 模式、深度缩放与 Dolly Zoom
- 支持 PLY/SPZ/KSPLAT 导出与原生 SPLAT 输入直读预览

## 适用场景

- 把单张照片转成可交互查看的 3D 高斯泼溅场景
- 在 ComfyUI 工作流中预览和导出已有 SPLAT/PLY 文件
- 调节深度与相机参数生成立体（side-by-side）图像

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: A standalone ComfyUI custom-node package for generating a 3D Gaussian Splat from a single photograph or previewing a
> L9: The package can run Apple's SHARP model on a ComfyUI image, or accept an existing native ComfyUI `SPLAT` input / Gau
> L11: SHARP is a **single-image view-synthesis model**, not a full scene-generation or multi-view reconstruction system. 

## 星数曲线

```mermaid
xychart-beta
    title "Well-Made/ComfyUI-SHARP-Gaussian-Stereo 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 13 --> 27
    line [14, 18, 19, 21, 22, 23, 22, 23, 24, 25, 26, 26]
```

2026-11-28 14 → 2026-12-26 26（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f8885a55da64` · [字段定义](../../DATASET.md)*
