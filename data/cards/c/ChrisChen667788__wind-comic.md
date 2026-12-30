# ChrisChen667788/wind-comic

⭐ 788 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ChrisChen667788/wind-comic) · [官网](https://github.com/ChrisChen667788/wind-comic/blob/main/docs/creator-guide.md) · 个人维护 · 中文 README

**自托管 AI 视频工作台：一行文本生成带配音字幕的短剧成片**

基于 Next.js 的自托管短剧/漫剧生产工作台：输入一行剧本，经 Writer、Director、Producer、Storyboard 等 8 角色多 agent 流水线产出剧本、角色设定、分镜、配音、BGM 与口型同步，最终导出带字幕的 MP4。提供 3D 布景排演（GLB 模型库、24 个内置白模）、镜头级重拍（Vision-Audit 重试与多引擎竞速）、实时多人协作时间线。LLM 网关支持 DeepSeek→MiniMax 降级，12+ 媒体引擎经统一路由接入；数据库双驱动 SQLite⇄PostgreSQL。未配置 API key 时可导入示例项目体验，实际生成会产生服务商费用。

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

- 8 角色多 agent 流水线，单行文本产出完整短剧成片
- 3D 排演与可复用 GLB 模型库（含 24 个 Blender 脚本生成的白模，MIT 许可）
- Vision-Audit 重试循环与 Seedance/Kling/Veo/Vidu 多引擎竞速
- LLM 网关无代码改动降级（DeepSeek→MiniMax），双数据库驱动

## 适用场景

- 把一句话剧本走完分镜、配音到成片的完整流程
- 团队多人协作剪辑时间线并逐镜头重拍
- 用 3D 模型库搭建场景后生成布局草图控制构图

## 场景标签

`多智能体` `视频生成` `语音合成` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Block the scene in 3D, reuse cast and props, review each shot, then export an MP4 with dialogue and subtitles.
> L45: Most "AI video" tools give you a 5-second clip from a one-line prompt. **Wind Comic gives you a finished short-form
> L62:  **System architecture** — five layers, top to bottom. The **Director** threads control across the seven pipeline a

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/wind-comic 星数(近 21 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 718 --> 852
    line [729, 740, 756, 762, 776, 790, 797, 811, 832, 835, 839, 840, 841, 794, 796, 777, 778, 779, 781, 785, 788]
```

2026-12-01 729 → 2026-12-30 788（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `eaca5659c924` · [字段定义](../../DATASET.md)*
