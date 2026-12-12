# Maliot100X/GTA6-AutoClipper-Agent

⭐ 3 · JavaScript · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/Maliot100X/GTA6-AutoClipper-Agent) · [官网](https://grok-bot.directory/bots/gta-6-automated-clipper) · 个人维护

**为 Grok/Claude agent 提供的 GTA 6 视频自动剪辑与多平台发布工具链**

面向 GTA 6 内容创作者的自动化流水线：按 views/hour 排序检索过去 24 小时视频，用响度峰值、PySceneDetect 与 faster-whisper 词级字幕挑出最佳片段，以 ffmpeg 模糊背景布局裁成 60-90 秒 1080x1920 竖版剪辑，生成各平台 SEO 文案，经拥有者确认后通过 Zernio/Postpone 发布到 6 个账号，并以 24-72 小时数据回喂下一轮选择。以 agent 技能形式组织（37 个 skills），配套 curl 一键安装脚本，需 ffmpeg、Python venv 及多个 API key。非官方粉丝项目，不隶属于 Rockstar Games。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 37 个 agent 技能，兼容 Grok Bot、Claude Code、Cursor、Codex
- full-view 布局：16:9 画面居中叠加模糊背景，不裁剪原始画面
- 发布前需拥有者逐条确认，API key 仅从环境变量读取
- Scout/Editor 多角色 crew 协作与每日 09:00 例行任务

## 适用场景

- 自动把 GTA 6 直播/游戏视频剪成竖版短视频并发到多个平台
- 让 agent 代替我完成选题、剪辑、SEO 与发布的完整流程
- 批量管理多个社媒账号的短视频发布节奏

## 场景标签

`工作流自动化` `图像视频处理` · 领域:效率与自动化

## 证据(README 行号)

> L5: **GTA 6 full video automation for Grok Bot / Claude agents.**
> L28: |2. **Best moment**|Scores moments by loudness spikes, hype words, action, "most replayed" and chat spikes. Keeps o
> L101: 37 agent skills in `skills/` (works with Grok Bot, Claude Code, Cursor, Codex):

## 星数曲线

```mermaid
xychart-beta
    title "Maliot100X/GTA6-AutoClipper-Agent 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a4b907684c4a` · [字段定义](../../DATASET.md)*
