# tgo-app-dev/vpipe

⭐ 310 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/tgo-app-dev/vpipe) · 个人维护 · 中文 README

**Apple Silicon 本地多模态 AI 流水线运行时**

面向 Apple Silicon Mac 的本地多模态 AI 运行时，将模型、媒体流、用户输入与工具动作组装为可检查的 C++ 流水线图。自带 Metal 推理内核，不依赖第三方张量运行时；通过权重流式与 4-bit 准备支持 16 GB 机型运行图像/视频生成。提供 macOS 应用（含 FFmpeg 打包版与精简版）与 Web UI 控制，支持 MiniMax H3 视频、Krea-2/FLUX 图像、Qwen 聊天与 VQA、ASR/TTS、本地工具调用等工作流，也可从源码构建（非 Apple 平台可构建可移植核心）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 Metal 内核推理，不使用 MPS/MLX，运行时小于 30 MB
- 权重流式与 4-bit 模型准备使 16 GB 基础款 Mac 可跑图像/视频生成
- 多模态图覆盖视频、音频、图像、文本与工具动作，支持 MCP 风格本地工具阶段
- macOS 应用（签名公证、自更新）+ 可从手机浏览器访问的 Web UI

## 适用场景

- 在 Mac 上本地做提示词驱动的图像编辑与视频生成
- 搭建实时 VQA/视频监控流水线（采集、检测、跟踪、叠加）
- 构建带沙箱文件/Shell/Python/网络工具的本地 AI agent
- 以可嵌入 C++ 运行时集成到开发者应用中

## 场景标签

`视频生成` `语音合成` `语音识别` `多模态` · 领域:内容生成

## 证据(README 行号)

> L146: **What is VPIPE?** VPIPE is a local multimodal AI runtime for Apple Silicon
> L5: - **Multimodal graph:** video, audio, images, text, and tool actions in one pipeline.
> L8: - **Out-of-the-box workflows:** image editing, MiniMax H3 video, Qwen chat, realtime VQA, ASR/TTS, and local tool ca

## 星数曲线

```mermaid
xychart-beta
    title "tgo-app-dev/vpipe 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 260 --> 314
    line [264, 266, 273, 274, 275, 277, 279, 280, 283, 286, 287, 289, 291, 294, 297, 301, 303, 304, 307, 308, 309, 310, 310]
```

2026-11-24 264 → 2026-12-23 310（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4e0fd87d285b` · [字段定义](../../DATASET.md)*
