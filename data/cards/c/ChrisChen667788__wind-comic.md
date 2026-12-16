# ChrisChen667788/wind-comic

⭐ 794 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ChrisChen667788/wind-comic) · [官网](https://github.com/ChrisChen667788/wind-comic) · 个人维护 · 中文 README

**多 Agent 流水线：一句话生成分镜短剧成片**

多 Agent AI 创作工作室，输入一句文本，依次产出剧本、角色设定、分镜、配音、时间线并导出 mp4。流水线含编剧、导演、制片、角色设计等八个角色，通过一致性契约交接；LLM 网关支持 DeepSeek→MiniMax 回退，12+ 媒体引擎经统一路由接入。提供实时多人协作时间线、导演控片台、单段重拍与逐帧检查。前端 Next.js，数据层支持 SQLite 与 PostgreSQL 双驱动。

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

- 八角色多 Agent 流水线，从一句话到成片 mp4
- LLM 网关支持 DeepSeek→MiniMax 零代码回退
- 12+ 媒体引擎经统一路由接入，多引擎竞速生成
- 段落级重拍与逐帧检查，仅重生成指定片段

## 适用场景

- 一句话生成带配音与 BGM 的短剧成片
- 长篇小说自动分集改编为系列短剧
- 团队实时协作剪辑与调整分镜时间线
- 对个别镜头做局部重拍而不重生成全片

## 场景标签

`多智能体` `视频生成` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One sentence in. A finished short-form drama out — script, cast, storyboards, voiceover, timeline, mp4.
> L6:  Multi-agent AI studio · reusable characters · novel→season splitting · director's control room · real-time collab ·
> L60:  **System architecture** — five layers, top to bottom. The **Director** threads control across the seven pipeline a

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/wind-comic 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 706 --> 853
    line [718, 719, 720, 721, 722, 725, 726, 727, 728, 729, 740, 756, 762, 776, 790, 797, 811, 832, 835, 839, 840, 841, 794]
```

2026-11-17 718 → 2026-12-16 794（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `b99278844129` · [字段定义](../../DATASET.md)*
