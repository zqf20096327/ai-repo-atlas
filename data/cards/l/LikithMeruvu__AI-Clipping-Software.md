# LikithMeruvu/AI-Clipping-Software

⭐ 47 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/LikithMeruvu/AI-Clipping-Software) · [官网](https://dqzlwjzg.manus.space) · 个人维护

**把长视频自动切成带字幕竖屏短视频的剪辑工具**

命令行/Web UI/MCP 服务器三种形态的长视频转短视频流水线：下载 → Whisper 词级时间戳转录（带缓存）→ LLM 选取片段并生成标题/钩子/话题标签/评分 → 静音跳剪 → 人脸跟踪重构图为 9:16 等比例 → 逐词动画字幕 → 响度归一化编码（有 GPU 时用 NVENC）。LLM 默认走 Gemini 原生 SDK，OpenAI 兼容端点已实现但未实测；LLM 失败时回退到确定性启发式并明示。附带 YouTube Shorts 发布/排期与性能统计功能，部分功能未实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 下载→转录→LLM 选段→人脸跟踪重构图→逐词字幕的完整流水线
- MCP 服务器暴露 clip_video/transcribe_video/render_clips 等工具供 AI agent 调用
- LLM 可切换 Gemini 原生 SDK 或任意 OpenAI 兼容端点
- YouTube Shorts 发布/排期（需自建 OAuth 客户端）

## 适用场景

- 把长播客或访谈自动剪成多条带字幕竖屏短视频
- 让 Claude Code/Cursor 等 agent 通过 MCP 驱动剪辑流程
- 挑选片段后用人脸跟踪自动重构图为竖屏/方形画幅
- 一键发布排期 YouTube Shorts 并查看预测分数对比

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Turn long videos (YouTube links or local files) into short, vertical, captioned clips — from the command line, a web
> L5: **Pipeline:** download → Whisper transcript (word timestamps, cached) → LLM picks viral moments (with hook, title, d
> L44: ## LLM providers

## 星数曲线

```mermaid
xychart-beta
    title "LikithMeruvu/AI-Clipping-Software 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-12-01"]
    y-axis "stars" 39 --> 48
    line [40, 41, 40, 41, 42, 43, 44, 45, 46, 47, 47]
```

2026-10-29 40 → 2026-12-01 47（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `7a9dbbd8dc66` · [字段定义](../../DATASET.md)*
