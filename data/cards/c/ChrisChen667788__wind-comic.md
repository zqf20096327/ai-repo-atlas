# ChrisChen667788/wind-comic

⭐ 832 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ChrisChen667788/wind-comic) · [官网](https://github.com/ChrisChen667788/wind-comic) · 个人维护 · 中文 README

**一句话生成完整短剧（剧本/分镜/配音/视频）的多 Agent 工作室**

基于 Next.js 的多 Agent AI 创作工作室：单行文本经 Writer、Director、Storyboard 等 8 个角色组成的流水线，产出剧本、角色设定、分镜、配音、时间线与最终 mp4。通过 LLM 网关接入可自选的大模型（含 DeepSeek→MiniMax 回退），12+ 媒体引擎经统一路由接入，含 Vision-Audit 重试循环与多引擎竞速机制；支持可复用角色、长篇小说自动分集、实时多人协作时间线与导演级取景/局部重拍控制。要求 Node 20+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 角色 multi-agent 流水线：一句话输出剧本、分镜、配音与 mp4
- LLM 网关自带回退链（DeepSeek→MiniMax）与 BYO LLM
- 12+ 媒体引擎接入统一路由，支持多引擎竞速与 Vision-Audit 重试
- 导演控制台：3D 取景、确定性构图审计、片段级局部重拍

## 适用场景

- 从一句话创意快速产出完整短剧成片
- 将长篇小说自动拆分为多集短剧
- 团队实时协作编辑视频时间线
- 逐帧检查并对指定片段做局部重拍而非整体重生成

## 场景标签

`多智能体` `视频生成` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One sentence in. A finished short-form drama out — script, cast, storyboards, voiceover, timeline, mp4.
> L6:  Multi-agent AI studio · reusable characters · novel→season splitting · director's control room · real-time collab ·
> L60:  **System architecture** — five layers, top to bottom. The **Director** threads control across the seven pipeline a

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/wind-comic 星数(近 21 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 702 --> 843
    line [713, 714, 718, 719, 720, 721, 722, 725, 726, 727, 728, 729, 740, 756, 762, 776, 790, 797, 811, 832, 832]
```

2026-11-12 713 → 2026-12-11 832（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `dfdd2b636c6e` · [字段定义](../../DATASET.md)*
