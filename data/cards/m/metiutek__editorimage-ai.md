# metiutek/editorimage-ai

⭐ 20 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/metiutek/editorimage-ai) · 个人维护

**自然语言驱动的开源分层图像编辑器，AI 代理可代为操作**

pedit 是一个免费开源的分层图像编辑器，提供画布、图层、蒙版、27 种混合模式、调整图层、滤镜等常规编辑功能，并支持生成填充、生成扩展、图生图、文生图、背景移除与放大。其特点是所有鼠标操作均可通过 MCP 工具由 AI 代理执行：编辑器本身即 MCP 服务器（http 模式与 stdio 模式），共 82 个工具与界面按钮调用相同操作。本地 AI（rembg/ONNX、OpenCV）或用户自有 API key 的在线服务均可。文档为 JSON 格式，所有编辑非破坏性，可撤销。以 Python 包形式安装，Web 界面运行于 127.0.0.1:8770。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 82 个 MCP 工具与界面按钮调用同一套操作，AI 与鼠标均可编辑
- 本地 AI 能力：rembg/ONNX 背景移除、OpenCV 物体移除与修复，可选 ComfyUI 或在线 API
- 像素图层以 ASCII 网格存储，pixel_read 可让代理核对绘制结果
- 非破坏性编辑：滤镜为图层效果条目，AI 抠图为蒙版，Ctrl+Z 可撤销

## 适用场景

- 用自然语言让 AI 代理完成抠图、扩图、调色等图像编辑
- 在 Claude Code / Cursor 中通过 MCP 批量或交互式修图
- 常规分层修图：图层、蒙版、混合模式、调整图层
- 像素画的网格绘制与调色板编辑

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L51: pedit is an image editor of the ordinary kind: a canvas, a stack of layers, masks, blend
> L54: The difference is that **everything you can do with the mouse, an AI can also do on command** —
> L75: |**AI locally, or online with your key**|Background removal (rembg/ONNX), object removal and spot healing (OpenCV, 

## 星数曲线

```mermaid
xychart-beta
    title "metiutek/editorimage-ai 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 8 --> 21
    line [9, 10, 11, 12, 15, 16, 17, 18, 19, 20, 20]
```

2026-11-22 9 → 2026-12-21 20（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `34d8ee7e5df1` · [字段定义](../../DATASET.md)*
