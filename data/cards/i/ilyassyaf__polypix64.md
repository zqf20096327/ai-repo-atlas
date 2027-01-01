# ilyassyaf/polypix64

⭐ 7 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/ilyassyaf/polypix64) · [官网](https://ilyassyaf.github.io/polypix64/) · 个人维护

**游戏开发者与像素画师的本地 AI 像素画工作台与 MCP 服务器**

用 Rust 编写的独立像素画工作室：内置 Web Studio、CLI 与 29 个工具的 MCP 服务器。核心是通过解耦的 ComfyUI 后端（BYOK 也可接云端）用 Wan 2.2 I2V 生成精灵图、四向/八向转向图、360° 转台视频动画；另含零 GPU 程序化 VFX 工作室、Pixel Lab 后处理（调色板/抖动/抠图/BEN3 背景擦除）、多层动画时间轴、等距 2:1 瓦片集与 Godot/Tiled 导出。单文件便携二进制分发，无需 Python 运行时（Managed ComfyUI 模式除外）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提示词生成精灵图（12 种风格、8 方向朝向、最高 1024×1024）
- Wan 2.2 I2V 四步视频动画与 360° 转台帧选择
- 零 GPU 程序化 VFX 工作室（24 个起步特效、JS 代码编辑器）
- 等距瓦片集一键导出 Tiled .tsx 与 Godot 4 .tres

## 适用场景

- 为游戏生成角色四向/八向行走动画与转向图
- 生成等距地形瓦片集并导入 Godot/Tiled
- 在浏览器中零 GPU 制作粒子与着色器特效
- 通过 MCP 服务器把像素画工具接入 agent 工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: > **9999-in-1 Local AI Pixel Cartridge** — A standalone Rust pixel-art studio, CLI, and 29-tool MCP server with a se
> L65: - **Prompted Sprite Generation**: 12 sprite styles, 10 retro eras, shading/lighting/view controls (`side`, `front`,
> L76: - **⚡ Pixel Lab, BEN3 AI Background Eraser & Interactive Chroma Key Retry**: Dedicated zero-GPU right-panel inspect

## 星数曲线

```mermaid
xychart-beta
    title "ilyassyaf/polypix64 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-21", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 8
    line [3, 4, 6, 7, 7]
```

2026-12-10 3 → 2027-01-01 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `dcdf2e817ac7` · [字段定义](../../DATASET.md)*
