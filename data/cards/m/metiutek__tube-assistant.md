# metiutek/tube-assistant

⭐ 49 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/metiutek/tube-assistant) · [官网](https://metiu.xyz/projects/tube-assistant/) · 个人维护

**全自动 YouTube 内容 agent：写稿、配音、剪辑、上传无人值守**

面向 YouTube 创作者的自动化 agent：每日定时读取频道分析数据，用 LLM 生成脚本，经 Edge TTS 合成旁白，从 Pexels 下载素材或可选 AI 生成片段，以 FFmpeg 剪辑并叠加 AI 缩略图，最终上传并排期发布。通过 Telegram 机器人控制（状态、强制执行、话题队列、发布时间等命令），支持流水线断点恢复。提供 TUI 与 CLI，支持 15 个 LLM 服务商切换；AI 视频生成与 vedit 编辑器为可选付费功能。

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

- 全流程流水线：选题→脚本→TTS→素材→剪辑→缩略图→上传
- 支持 15 个 LLM 服务商，含 OpenRouter 免费层与本地 Ollama
- Telegram 命令与自然语言控制，流水线检查点断点恢复
- 可选 AI 视频生成（Replicate/fal.ai/Luma）带单视频支出上限

## 适用场景

- 无人值守自动化运营无出镜 YouTube 频道
- 通过 Telegram 消息远程控制视频排期与选题
- 在免费 API 层级上零成本运行内容流水线

## 场景标签

`语音合成` `视频生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: **TubeAssistant** is an open-source AI agent that automates your entire YouTube workflow. It generates scripts with
> L40: - **Full pipeline automation** — from topic idea to published video, zero human input
> L136: 15 providers supported. Set `AI_SERVICE` in `.env` to switch at any time.

## 星数曲线

```mermaid
xychart-beta
    title "metiutek/tube-assistant 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 38 --> 50
    line [39, 40, 41, 42, 43, 44, 45, 44, 45, 47, 48, 49]
```

2026-11-18 39 → 2026-12-17 49（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `940ff27b3a41` · [字段定义](../../DATASET.md)*
