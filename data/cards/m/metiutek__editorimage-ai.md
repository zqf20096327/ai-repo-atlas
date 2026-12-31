# metiutek/editorimage-ai

⭐ 20 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/metiutek/editorimage-ai) · [官网](https://metiutek.github.io/editorimage-ai/) · 个人维护

**用自然语言驱动的开源分层图像编辑器，AI 代理可代为操作**

pedit 是一个本地运行的分层图像编辑器（MCP 服务器形式），提供图层、蒙版、27 种混合模式、调整图层、仿制图章等常规编辑功能，并支持生成式填充、扩图、图生图、文生图、背景去除与放大。编辑器本身即 MCP 服务器，83 个工具与界面按钮对应同一套操作，可被 Claude Code、Cursor、Codex 等 MCP 客户端驱动；AI 功能可用本地模型（rembg/ONNX、ComfyUI）或用户自备的 OpenAI/Gemini/Stability/Replicate API key。通过 uv 安装，浏览器界面运行在 127.0.0.1:8770。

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

- 83 个 MCP 工具与界面按钮调用同一套编辑操作
- 非破坏性编辑：滤镜为图层效果、AI 抠图为蒙版，可逐步撤销
- AI 能力本地（rembg/ONNX、OpenCV、ComfyUI）或在线 API key 双路径
- agent 自检机制：preview 返回渲染图、analyze_image 量化测量、review_image 标记问题

## 适用场景

- 用自然语言让 AI 代理完成抠图、扩图、调色等修图任务
- 手工修图与 AI 修图混合进行，随时用鼠标修正
- 通过 Claude Code/Cursor 等 MCP 客户端批量或原子化执行编辑序列
- 本地像素画（pixel art）创作与校验

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5:  A free, layered photo editor — a Photoshop / GIMP alternative — that an AI agent can use for you.
> L55: The difference is that **everything you can do with the mouse, an AI can also do on command** —
> L84: The running editor **is** an MCP server at `http://127.0.0.1:8770/mcp/`. An agent connected

## 星数曲线

```mermaid
xychart-beta
    title "metiutek/editorimage-ai 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-31"]
    y-axis "stars" 10 --> 21
    line [11, 12, 15, 16, 17, 18, 19, 20, 20]
```

2026-12-01 11 → 2026-12-31 20（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8476ecc21fcd` · [字段定义](../../DATASET.md)*
