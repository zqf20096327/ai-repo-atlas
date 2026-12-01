# mikkel/ComfyUI-text-overlay

⭐ 67 · Python · 推送 2026-11-19 · [GitHub](https://github.com/mikkel/ComfyUI-text-overlay) · 个人维护

**ComfyUI 图像文字叠加插件：自定义字体/对齐/位置**

为 ComfyUI 提供文字叠加功能的插件节点：在图像上叠加文本，可指定 x/y 坐标、系统内任意字体路径、字号、相对 x 坐标的左/中/右对齐以及 RGB 颜色。默认使用 Arial，缺失时回退到 Pillow 内置字体。批处理时对每一帧输出叠加结果。需在 ComfyUI 同一环境中安装 requirements.txt 并重启 ComfyUI，要求 Python 3.11 或更新版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持指定 x/y 坐标定位文字
- 通过字体路径使用系统内任意字体
- 支持左/中/右对齐与 RGB 颜色定义
- 批处理时对每帧应用文字叠加

## 适用场景

- 在 ComfyUI 工作流中给生成的图像批量叠加字幕或水印文字
- 配合 controlnet 在图像指定位置添加文字
- 按需自定义字体、字号与颜色的图像标注

## 场景标签

 · 领域:图像生成工具插件

## 证据(README 行号)

> L1: # ComfyUI - Text Overlay Plugin
> L6: The ComfyUI Text Overlay Plugin provides functionalities for superimposing text on images. Users can select differen
> L33: Use Python 3.11 or newer and install `requirements.txt` in the same ComfyUI environment, then restart ComfyUI. Pill

## 星数曲线

```mermaid
xychart-beta
    title "mikkel/ComfyUI-text-overlay 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-11-13", "2026-12-01"]
    y-axis "stars" 64 --> 68
    line [66, 65, 66, 67, 67]
```

2026-10-29 66 → 2026-12-01 67（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d43a02b3d244` · [字段定义](../../DATASET.md)*
