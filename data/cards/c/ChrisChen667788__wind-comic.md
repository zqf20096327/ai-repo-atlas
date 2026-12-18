# ChrisChen667788/wind-comic

⭐ 796 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ChrisChen667788/wind-comic) · [官网](https://github.com/ChrisChen667788/wind-comic) · 个人维护 · 中文 README

**一句话生成完整短剧的多 Agent AI 创作工作室**

基于 Next.js（Node 20+）的 Web 应用，将一句话文本经 8 角色多 Agent 流水线（Writer/Director/Producer/Character Designer/Storyboard 等）转化为完整短剧：剧本、角色设定、多镜头分镜、配音、BGM、口型同步与最终 mp4。带导演控片台（3D 机位/走位）、实时多人时间线协作、长篇小说自动分集、片段重拍与逐帧检查。LLM 网关支持自带模型（BYO LLM）并可无代码切换 DeepSeek→MiniMax 回退；12+ 媒体引擎经统一路由接入；数据层为 SQLite⇄PostgreSQL 双驱动。MIT 许可，提供 npm/docker 等安装途径。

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

- 8 角色多 Agent 流水线：一句话产出剧本、分镜、配音与 mp4
- LLM 网关自带模型（BYO LLM），DeepSeek→MiniMax 无代码回退
- 导演控片台：3D 机位/走位几何推导镜头景别与角度
- 片段级重拍与逐帧检查，视觉审计低于 70 分自动重生成

## 适用场景

- 一句话生成竖屏短剧并直接导出 mp4
- 团队多人协作编辑短片时间线
- 将长篇小说自动拆分为多集短剧

## 场景标签

`多智能体` `视频生成` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One sentence in. A finished short-form drama out — script, cast, storyboards, voiceover, timeline, mp4.
> L44: It works because it doesn't try to be one giant model. It's an **honest multi-agent pipeline** where each role (Wri

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/wind-comic 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 708 --> 853
    line [720, 721, 722, 725, 726, 727, 728, 729, 740, 756, 762, 776, 790, 797, 811, 832, 835, 839, 840, 841, 794, 796, 796]
```

2026-11-19 720 → 2026-12-18 796（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ec8a3f05dc55` · [字段定义](../../DATASET.md)*
