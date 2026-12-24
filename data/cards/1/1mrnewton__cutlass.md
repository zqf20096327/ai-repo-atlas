# 1mrnewton/cutlass

⭐ 117 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/1mrnewton/cutlass) · [官网](https://cutlass.sh) · 个人维护

**开源多平台时间线视频剪辑器：内置 AI 助手与 MCP 服务器**

以 Rust 编写的时间线视频剪辑器，覆盖桌面（macOS/Windows/Linux）与 iOS/Android。剪辑、变速、调色、276 种效果、211 种转场、字幕、跟踪、画面与声音处理、导出等功能均可手动完成，也可用自然语言让助手在时间线上生成可撤销的编辑。编解码器为仓库内自研 Rust 实现，不打包 FFmpeg；机器学习模型在本地设备运行，素材不上传。助手默认连接本机模型运行器，也可配自己的密钥用云端模型，并可经 `cutlass mcp` 被外部 agent 驱动。部分功能（录音、生成式工具、手机端助手等）尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 AI 助手：自然语言编辑项目，每轮变更一步可撤销
- 自研 Rust 编解码器（H.264/HEVC/AV1/ProRes 等），不依赖 FFmpeg
- 设备端模型：字幕（Parakeet/Whisper）、背景移除、跟踪、语音处理
- `cutlass mcp` 提供 MCP 服务器，Claude 等 MCP 客户端可编辑项目

## 适用场景

- 在本地离线剪辑视频并导出多种格式
- 用对话描述剪辑意图，由助手在时间线上完成
- 让外部 MCP 客户端批量操作 Cutlass 项目

## 场景标签

`AI 助手` `语音识别` `图像视频处理` · 领域:对话与助手

## 证据(README 行号)

> L23: Cutlass is a timeline video editor. Bring in footage, sound and pictures, cut them on tracks, add text, effects and
> L79: - **It runs on your machine.** By default the assistant talks to a model runner on your own computer, such as Ollam
> L149: |`crates/agent`, `crates/agent-cloud`|The assistant: its tools, skills and MCP, and the cloud model with your own 

## 星数曲线

```mermaid
xychart-beta
    title "1mrnewton/cutlass 星数(近 19 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 83 --> 120
    line [86, 87, 88, 89, 91, 94, 95, 96, 98, 100, 102, 103, 105, 107, 108, 110, 112, 116, 117]
```

2026-11-30 86 → 2026-12-24 117（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e9cce0c68ec1` · [字段定义](../../DATASET.md)*
