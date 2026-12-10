# ChrisChen667788/wind-comic

⭐ 832 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ChrisChen667788/wind-comic) · [官网](https://github.com/ChrisChen667788/wind-comic) · 个人维护 · 中文 README

**多 Agent 管线：一句话生成完整短剧（剧本到 mp4）**

基于 Next.js（Node 20+）的多 Agent AI 创作工作室：从一句话输入生成剧本、角色设定、多镜头分镜、配音、BGM、口型同步与最终 mp4。核心机制是 Writer/Director/Producer 等 8 个角色组成的管线，通过一致性契约交接产物；含 LLM 网关（可回退 DeepSeek→MiniMax）、12+ 媒体引擎路由、Vision-Audit 重试循环、多引擎竞速、实时多人协作时间线与导演控片台。提供 BYO LLM 配置、SQLite/PostgreSQL 双驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 角色 Agent 管线（Writer/Director/Producer 等）带一致性契约交接
- LLM 网关支持 DeepSeek→MiniMax 回退，12+ 媒体引擎经统一路由接入
- 分段重拍：仅重生成选中片段并原位拼接，帧级检查器定位问题帧
- 实时多人协作时间线与 3D 导演控片台（摆位演员与相机）

## 适用场景

- 一句话生成带配音与口型同步的完整短剧
- 长篇小说自动分集改编剧本
- 团队通过实时协作时间线共同剪辑
- 生成前用构图审计预检镜头是否出框/遮挡

## 场景标签

`多智能体` `视频生成` `AI 写作` `语音合成` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One sentence in. A finished short-form drama out — script, cast, storyboards, voiceover, timeline, mp4.
> L40: It works because it doesn't try to be one giant model. It's an **honest multi-agent pipeline** where each role (Wri
> L55:  **System architecture** — five layers, top to bottom. The **Director** threads control across the seven pipeline a

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/wind-comic 星数(近 21 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 700 --> 844
    line [712, 713, 714, 718, 719, 720, 721, 722, 725, 726, 727, 728, 729, 740, 756, 762, 776, 790, 797, 811, 832]
```

2026-11-11 712 → 2026-12-10 832（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7f83aac667b2` · [字段定义](../../DATASET.md)*
