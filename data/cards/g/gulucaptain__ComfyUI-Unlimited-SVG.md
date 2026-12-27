# gulucaptain/ComfyUI-Unlimited-SVG

⭐ 3 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/gulucaptain/ComfyUI-Unlimited-SVG) · 个人维护 · 中文 README

**ComfyUI 节点包：用 Baidu Unlimited-SVG 将图片转为可编辑 SVG**

围绕 Baidu 开源 Unlimited-SVG 模型（图生 SVG）构建的 ComfyUI 节点集，提供 Backend（vLLM 服务器或进程内加载）、Image → SVG、Save SVG、SVG → Image 及视频驱动 SVG 动画等节点；额外处理尺寸映射回原图比例、透明背景保持、截断修复与重复 id 重命名。支持 git clone 安装为 custom node、Python 包、CLI 与 Gradio demo 四种用法。模型需 x86-64 Linux 与支持 BF16 的 NVIDIA GPU；动画管线尚未在真实 I2V 视频上验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ComfyUI 节点：Backend / Image → SVG / Save SVG / SVG → Image / Animate SVG from Video
- 输出映射回原图尺寸比例，透明 PNG 保持透明背景
- 截断闭合、退化重复剔除、重复 id 重命名等输出修复
- 视频驱动的 SMIL 动画 SVG，结果仍可在 Figma/Illustrator/Inkscape 编辑

## 适用场景

- 在 ComfyUI 工作流里把图标、logo、扁平插画矢量化
- 批量将透明背景 PNG 转为可编辑 SVG
- 用 I2V 视频驱动静态 SVG 生成动画

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L10:  Turn icons, logos and flat illustrations into small, editable SVG — inside ComfyUI, on your own GPU.
> L21: - **ComfyUI nodes**: `Backend` (vLLM server or in-process) → `Image → SVG` → `Save SVG` / `SVG → Image`, plus `Anim

## 星数曲线

```mermaid
xychart-beta
    title "gulucaptain/ComfyUI-Unlimited-SVG 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-27 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `54346108438e` · [字段定义](../../DATASET.md)*
