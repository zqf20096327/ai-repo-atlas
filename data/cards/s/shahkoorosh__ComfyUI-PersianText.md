# shahkoorosh/ComfyUI-PersianText

⭐ 33 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/shahkoorosh/ComfyUI-PersianText) · [官网](https://kooroshghotb.dev) · 个人维护

**ComfyUI 文本渲染节点：支持波斯语/阿拉伯语排版样式**

作为 ComfyUI 自定义节点运行，将波斯语/阿拉伯语/英语文本渲染为图像与蒙版，供 Stable Diffusion 工作流使用。v2.0 起支持双语混合排版并为两种语言分别选择字体，处理 RTL/LTR 方向与字形连结；样式参数涵盖字号、调色板或 HEX 颜色、水平垂直对齐、旋转、X/Y 偏移、阴影（距离/模糊/颜色）、画布尺寸（1–4096 像素）与透明背景。依赖 python-bidi 包，其 C 扩展在 Windows 便携版嵌入式 Python 环境下可能需要安装构建工具或预编译 wheel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 渲染波斯语/阿拉伯语/英语及混合文本，处理 RTL/LTR 与字形连结
- 样式参数覆盖颜色、对齐、旋转、偏移与可定制阴影
- 画布尺寸 1×1 至 4096×4096，支持透明背景输出
- 支持从 Fonts 文件夹加载 .ttf/.otf 自定义字体

## 适用场景

- 为 Stable Diffusion 工作流生成含波斯语/阿拉伯语的图文素材
- 制作多语言海报与设计排版图
- 在 ComfyUI 中输出可复用的文本图像与蒙版

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L10: **PersianText Node** is a ComfyUI tool for creating styled text in **Persian/Farsi**, **Arabic**, and **English/Lat
> L44: - **Multilingual Support**: Renders Persian, Arabic, and English text with proper RTL/LTR and glyph shaping.
> L64: 1. Go to comfyUI custom_nodes folder, `ComfyUI/custom_nodes/`

## 星数曲线

```mermaid
xychart-beta
    title "shahkoorosh/ComfyUI-PersianText 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-12-31 32 → 2027-01-02 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `036b65d95a00` · [字段定义](../../DATASET.md)*
