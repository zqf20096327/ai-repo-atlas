# ChrisChen667788/wind-comic

⭐ 777 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ChrisChen667788/wind-comic) · [官网](https://github.com/ChrisChen667788/wind-comic) · 个人维护 · 中文 README

**多 Agent AI 流水线：一句话文本生成完整短剧成片**

面向个人创作者与团队的短剧生成工作室：输入一句话，经 8 角色多 Agent 流水线（编剧、导演、制片、角色设计、分镜、口型、剪辑等）产出剧本、角色设定、分镜、配音、时间线与 mp4。采用 LLM 网关与 12+ 媒体引擎路由（多引擎竞速，先产出合格片段者胜），包含 Vision-Audit 重试循环、3D 模型库与导演控片台、实时多人协作时间线。数据库双驱动 SQLite/PostgreSQL，需 Node 20+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 角色多 Agent 流水线：文本→剧本→分镜→配音→mp4
- LLM 网关带回退（DeepSeek→MiniMax），12+ 媒体引擎经统一路由接入
- Vision-Audit 重试循环（低于 70 分镜头自动重生成）与多引擎竞速
- 3D 模型库复用（GLB 上传，24 个内置白模，Blender 脚本生成）

## 适用场景

- 把一句创意或长篇小说快速拆分为可成片的短剧集
- 团队协作编辑时间线并逐镜头导演式重拍
- 用统一角色设定保证多镜头角色一致性

## 场景标签

`多智能体` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One sentence in. A finished short-form drama out — script, cast, storyboards, voiceover, timeline, mp4.
> L59:  **System architecture** — five layers, top to bottom. The **Director** threads control across the seven pipeline a
> L44: It works because it doesn't try to be one giant model. It's an **honest multi-agent pipeline** where each role (Wri

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/wind-comic 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-23"]
    y-axis "stars" 711 --> 852
    line [722, 725, 726, 727, 728, 729, 740, 756, 762, 776, 790, 797, 811, 832, 835, 839, 840, 841, 794, 796, 777, 777]
```

2026-11-24 722 → 2026-12-23 777（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a2c6e1913d5a` · [字段定义](../../DATASET.md)*
