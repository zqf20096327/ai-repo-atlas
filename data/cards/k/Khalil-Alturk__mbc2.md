# Khalil-Alturk/mbc2

⭐ 3 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Khalil-Alturk/mbc2) · 个人维护 · 中文 README

**自托管桌面工具：AI 检测并剪切视频中的敏感镜头**

用 Rust 编写的桌面应用（GUI + CLI），调用 FFmpeg 按 2 帧/秒采样视频画面，将每秒帧图与用户规则一起发给 AI 决策模型（OpenRouter 上的 Jev 或 Google Gemini Decision 2），按概率阈值标记含裸露、法式吻等内容的片段，并按镜头边界重编码剪切，输出 .clean.mp4，原文件不动。默认规则可用自然语言编辑，支持批量处理、剪切前人工审核、分数缓存与硬件 GPU 编码器自动回退。需外部 ffmpeg 与 API key；Windows/macOS/Linux 提供预编译二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言定义检测规则，支持自定义（吸烟、血腥等）与阈值调节
- 每秒分数缓存，调整阈值重跑不重复付费
- Gemini 视频预筛模式降低约 85% API 成本
- 自动检测 h264_nvenc/qsv/amf/videotoolbox 硬件编码并回退 libx264

## 适用场景

- 批量过滤整季动画或剧集的裸露镜头供家庭观看
- 让 Claude Code 等 agent 通过技能扫描并剪切视频片段
- 把指定镜头（如吸烟场景）提取为独立片段

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L8: **Automatically detect and cut nudity, NSFW scenes, French kisses, or any custom unwanted shots from movies, anime, 
> L10: An open-source, self-hosted desktop app (GUI + CLI) written in **Rust** using **FFmpeg** and fast AI decision model
> L145: 1. ffmpeg reads the video once. It samples 2 frames per second at 768 px wide

## 星数曲线

```mermaid
xychart-beta
    title "Khalil-Alturk/mbc2 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [4, 3, 3]
```

2026-12-20 4 → 2026-12-26 3（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0604850e18d6` · [字段定义](../../DATASET.md)*
