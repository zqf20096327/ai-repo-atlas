# yourzero/popup-video

⭐ 3 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/yourzero/popup-video) · 个人维护

**家庭媒体库的 Pop-Up Video：本地 LLM 在播放时弹出无剧透花絮气泡**

为自建媒体服务器上的电影和录制的体育比赛复刻 VH1 Pop-Up Video：本地 LLM 借助 Wikipedia 与 SearXNG 检索资料，依据字幕时间线生成约 45 条绑定到对白行的花絮气泡，经证据引文、剧透审查、观众已知信息三轮检查淘汰三分之一到一半，由服务器脚本通过 adb 轮询电视并推送到 Android TV 盒子上的悬浮应用逐秒显示。要求 OpenAI 兼容端点的本地 LLM、Docker 服务器与 Jellyfin 库；作者自述为个人客厅环境公开，需自行调试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 气泡按字幕行定时，系统悬浮层覆盖任意播放应用（Plex/Jellyfin 等）
- 三重剧透检查：引文逐字证据、剧情进度审查、按观看进度裁剪已知信息
- 录制比赛支持大场面预告、长镜头提示与实验性阵型标签
- cue 文件为纯 JSON，可人工修正或自写，每 30 秒重读

## 适用场景

- 看电影时在电视上叠加无剧透的幕后花絮气泡
- 回看录制的橄榄球比赛时不错过关键回合
- 为流媒体上的电影按片名生成花絮

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **Trivia bubbles over whatever is playing on your TV.** A local LLM reads up on the film (or the two teams),
> L113: - A **local LLM** behind an OpenAI-compatible endpoint with tool calling. Built with a 27B model on a home GPU
> L116: - For the full pipeline, a **Jellyfin** library (the scripts borrow its ffmpeg and read `movie.nfo`). The player

## 星数曲线

```mermaid
xychart-beta
    title "yourzero/popup-video 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6e37c6d015d3` · [字段定义](../../DATASET.md)*
