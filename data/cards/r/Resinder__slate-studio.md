# Resinder/slate-studio

⭐ 4 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Resinder/slate-studio) · 个人维护

**在本地电脑把几句话生成完整影片的 AI 工作室**

本地运行的影片/广告生成工作室：输入几句话或脚本，自动产出分镜、逐场景渲染、配音配乐并剪辑成片，支持改一处只重渲染该处。功能覆盖图像海报、SVG 标志、3D 模型、配音翻译、时间线剪辑，可导出 YouTube/Reels/TikTok 尺寸或 DaVinci Resolve/Premiere Pro 工程。全程本地运行，无需云端与账号，另提供手机端控制与开放 API/MCP 接口。Windows 提供一键 ZIP 启动，Linux/macOS 需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 几句话生成带分镜、配音、音乐、字幕的完整影片，支持局部重渲染
- 本地图像（ComfyUI）、语音（llama.cpp）、配音（whisper.cpp/sherpa-onnx）、写手（Ollama）引擎编排
- 海报、SVG 标志、3D 模型、产品照、配音翻译等衍生能力
- 开放 API 供 n8n/Make/脚本调用，支持 Claude/Cursor 等 MCP 助手

## 适用场景

- 本地离线生成短视频广告与宣传片
- 为社媒批量产出不同尺寸的海报与配图
- 把外语视频用原人声配音翻译
- 用手机在同一 Wi-Fi 下控制电脑端生成与剪辑

## 场景标签

`视频生成` `图像生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5:  Films from a few sentences, made on your own computer.
> L6: Story, storyboard, scenes, voices, music and the final cut. Free and open source, no cloud, no account.
> L19: 3. **Render.** Slate Studio films every scene, checks it against the storyboard, speaks, scores and mixes it.

## 星数曲线

```mermaid
xychart-beta
    title "Resinder/slate-studio 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7834897bea16` · [字段定义](../../DATASET.md)*
