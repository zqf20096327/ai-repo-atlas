# nicedreamzapp/nicedreamzapp

⭐ 32 · Swift · 推送 2026-12-08 · [GitHub](https://github.com/nicedreamzapp/nicedreamzapp) · [官网](https://github.com/nicedreamzapp) · 个人维护

**个人项目主页：本地与端侧 AI 应用及工具合集**

开发者 Matt Macosko 的个人 README，收录以 Apple Silicon 本地运行为核心的多个项目：RealTime AI Cam（离线实时视觉描述 App）、Claude Code Local（本地模型驱动 Claude Code）、lfm-tool-calls 代理、nemotron-omni-mlx 运行时、Browser Agent，以及 5 款已在 App Store 和 Google Play 上架的应用。附有盲评基准、量化体积与分数关系、下载量数据表，并列出面向农场机器人、无网环境的延伸计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RealTime AI Cam：离线识别 601 类物体、读文本、LiDAR 测深、场景描述
- Claude Code Local：配额用尽后切换本地模型（MLX/llama.cpp）继续运行
- lfm-tool-calls：将 Liquid AI LFM 工具调用解析为 OpenAI 兼容格式
- 自建盲评基准：27 张盲人视角照片、96 分制、隐藏模型名评判

## 适用场景

- 在无网络环境下用手机实时识别物体并朗读场景
- Claude Code 配额用尽后用本地模型继续会话
- 为 Apple Silicon 上的 Omni 视觉/音频模型提供 MLX 运行时

## 场景标签

`编码 Agent` `目标检测` `OCR` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L21:  RealTime AI Cam. Point your camera: it names 601 objects, reads text, measures depth with LiDAR and describes the 
> L47:  Claude Code Local. Run Claude Code on your own machine: Mac (MLX), Linux and Windows (llama.cpp). Hit your limit, 

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/nicedreamzapp 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-23", "2026-12-05", "2026-12-09"]
    y-axis "stars" 28 --> 33
    line [29, 30, 32, 32]
```

2026-11-10 29 → 2026-12-09 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `afbdf1c4bf38` · [字段定义](../../DATASET.md)*
