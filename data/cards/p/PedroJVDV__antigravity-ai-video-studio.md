# PedroJVDV/antigravity-ai-video-studio

⭐ 6 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/PedroJVDV/antigravity-ai-video-studio) · 个人维护

**为 AI agent 提供的本地视频剪辑与动效技能库**

面向 Google Antigravity（兼容 Claude Code、Cursor、Codex）的视频剪辑技能集合：核心技能覆盖基于 faster-whisper 词级转录的粗剪/静音删除、9:16 竖屏重构、Anime.js 与 Three.js 动效制作、参考视频逐帧逆向分析，配合 ffmpeg/ffprobe 与 HyperFrames 预览导出。另附按需加载的 324 个扩展技能（云生成技能需用户自备账号与 API key），并提供按模型档位（低/中/高）分配任务的 token 管理策略。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 faster-whisper 词级时间戳的粗剪、死空气删除与音频校验剪切点
- 324 个按需加载技能库（仅匹配任务的 SKILL.md 进入上下文）
- HyperFrames Studio 导出前时间线预览与聊天批注修改
- 参考视频逐帧逆向分析，提取节奏、镜头、叠层与音效为可复用蓝图

## 适用场景

- 通过对话让 AI agent 自动完成口播/教程/游戏视频的粗剪与字幕
- 从长视频中提取亮点重构为 Shorts/Reels/TikTok 竖屏视频
- 分析参考视频的剪辑与动效手法并生成可复用蓝图
- 用 HTML/CSS/JS 与 Anime.js/Three.js 制作确定性动效图形

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L11: A **100% local, zero-subscription AI video editing and motion graphics studio** built for **Google Antigravity** (a
> L67: Beyond the core pipeline, the repository ships a large, categorized skill library that the agent loads **on demand*

## 星数曲线

```mermaid
xychart-beta
    title "PedroJVDV/antigravity-ai-video-studio 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-21", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-17 3 → 2027-01-01 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `71082613c14d` · [字段定义](../../DATASET.md)*
