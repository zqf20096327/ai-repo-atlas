# metiutek/tube-assistant

⭐ 49 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/metiutek/tube-assistant) · [官网](https://metiu.xyz/projects/tube-assistant/) · 个人维护

**为 YouTube 创作者提供全自动视频生产流水线**

开源 Python AI agent，按用户设定时间每日自动执行：读取频道分析数据、用 LLM 生成脚本、Edge TTS 合成旁白、从 Pexels 下载素材或调用 AI 视频模型生成片段、FFmpeg 剪辑、生成 AI 缩略图并上传 YouTube。全程通过 Telegram bot 控制（状态、队列、发布时间、自然语言指令），带管线断点恢复。LLM 支持 15 个服务，图像生成支持本地 Stable Diffusion WebUI 与多个云服务；可选 vedit 编辑器与 AI 视频生成（有单视频花费上限）。需要 Python 3.11、FFmpeg、Google OAuth、Telegram bot 与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从选题到发布的完整流水线：分析→脚本→TTS→素材→剪辑→缩略图→上传
- 支持 15 个 LLM 服务，通过 AI_SERVICE 环境变量切换
- Telegram bot 控制，支持自然语言指令与话题队列
- AI 视频生成为可选项，带单视频片段上限与 Pexels 回退

## 适用场景

- 无人值守地每日自动发布 YouTube 视频
- 通过 Telegram 远程管理频道内容队列
- 用免费层服务（OpenRouter/Pexels/Edge TTS）零成本运行内容流水线

## 场景标签

`图像生成` `语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L17: **TubeAssistant** is an open-source AI agent that automates your entire YouTube workflow. It generates scripts with
> L87: - **AI script generation** — LLM writes the script based on your niche and what's performing
> L98: - **Telegram control** — send a message, the agent obeys. Stop, force, queue topics, check stats

## 星数曲线

```mermaid
xychart-beta
    title "metiutek/tube-assistant 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-23", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 39 --> 50
    line [40, 41, 42, 43, 44, 45, 44, 45, 47, 48, 49, 49]
```

2026-11-19 40 → 2026-12-18 49（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e1ec7b8a3fe4` · [字段定义](../../DATASET.md)*
