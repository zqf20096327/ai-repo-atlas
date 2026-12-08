# ChrisChen667788/wind-comic

⭐ 811 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/ChrisChen667788/wind-comic) · [官网](https://github.com/ChrisChen667788/wind-comic) · 个人维护 · 中文 README

**多 Agent 流水线：一句话生成完整短剧（剧本/分镜/成片）**

基于 Next.js 的多 Agent AI 创作工作室，将一句话文本经 Writer、Director、Character Designer、Storyboard 等八个角色组成的流水线处理，输出剧本、角色设定、分镜、配音、时间线与 mp4。采用 LLM 网关（可回退 DeepSeek→MiniMax）与 12+ 媒体引擎路由，支持 BYO LLM、可复用角色、小说自动分集、导演控片台、实时多人协作时间线与 Vision-Audit 重试循环（低于 70 分的镜头自动重生成）。依赖 Node 20+ 与 ffmpeg，数据层支持 SQLite/PostgreSQL 双驱动。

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

- 八角色多 Agent 流水线：一句话生成剧本、分镜、配音到 mp4
- LLM 网关多模型回退与 12+ 媒体引擎统一路由（多引擎赛跑取首个合格片段）
- 导演控片台：演员/机位摆位生成 staging 指令与布局草图，生成前做确定性构图审计
- 片段级重拍与逐帧检查：仅重生成选定时间段并在同一路径内重编码

## 适用场景

- 从一句话创意快速产出带配音与 BGM 的竖屏/横屏短剧
- 把长篇小说自动分集并批量生成分镜
- 团队通过实时协作时间线共同剪辑与重拍镜头

## 场景标签

`多智能体` `视频生成` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One sentence in. A finished short-form drama out — script, cast, storyboards, voiceover, timeline, mp4.
> L40: It works because it doesn't try to be one giant model. It's an **honest multi-agent pipeline** where each role (Wri
> L55:  **System architecture** — five layers, top to bottom. The **Director** threads control across the seven pipeline a

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/wind-comic 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 697 --> 806
    line [706, 712, 713, 714, 718, 719, 720, 721, 722, 725, 726, 727, 728, 729, 740, 756, 762, 776, 790, 797, 797]
```

2026-11-08 706 → 2026-12-08 797（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `3131e418a641` · [字段定义](../../DATASET.md)*
