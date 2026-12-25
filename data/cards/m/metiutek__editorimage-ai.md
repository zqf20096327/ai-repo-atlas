# metiutek/editorimage-ai

⭐ 20 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/metiutek/editorimage-ai) · 个人维护

**开源 AI 图像编辑器：用自然语言驱动图层/生成式填充，MCP 供 agent 操作**

名为 pedit 的分层图像编辑器，含图层、蒙版、混合模式、滤镜等常规编辑功能，并提供生成式填充/扩展、图生图、文生图、背景移除与放大等 AI 能力。编辑器本身作为 MCP 服务器运行于本地 8770 端口，提供 82 个 MCP 工具，与界面按钮执行相同操作，可被 Claude Code、Cursor、Codex 等客户端调用。AI 部分可本地运行（rembg/ONNX、OpenCV）或使用用户自备的 OpenAI、Gemini、Stability、Replicate、OpenRouter API key，通过 uv 安装，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 82 个 MCP 工具与界面按钮执行相同编辑操作
- 非破坏性编辑：AI 抠图为蒙版、对象移除为新图层补丁
- 本地 AI（rembg/ONNX、OpenCV）或自备 API key 的在线服务
- analyze_image/review_image 让 agent 度量并自查编辑结果

## 适用场景

- 用自然语言完成抠图、扩图、修图等批量编辑
- 让 Claude Code 等 agent 通过 MCP 自动操作图像文档
- 不破坏原图的分层修图与像素画绘制

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3:  pedit — open-source AI image editor you can drive with words (MCP)
> L5:  A free, layered photo editor — a Photoshop / GIMP alternative — that an AI agent can use for you.
> L76: |**AI locally, or online with your key**|Background removal (rembg/ONNX), object removal and spot healing (OpenCV, 

## 星数曲线

```mermaid
xychart-beta
    title "metiutek/editorimage-ai 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-25"]
    y-axis "stars" 8 --> 21
    line [9, 10, 11, 12, 15, 16, 17, 18, 19, 20, 20]
```

2026-11-26 9 → 2026-12-25 20（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `94abff1006fa` · [字段定义](../../DATASET.md)*
