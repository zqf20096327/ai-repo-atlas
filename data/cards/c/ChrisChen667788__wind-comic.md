# ChrisChen667788/wind-comic

⭐ 796 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ChrisChen667788/wind-comic) · [官网](https://github.com/ChrisChen667788/wind-comic) · 个人维护 · 中文 README

**多 Agent 流水线：一句话生成完整短剧（剧本到成片）**

以 Next.js 构建的多 Agent AI 创作工作室：输入一句话，依次生成剧本、角色设定、分镜、配音、BGM、时间线并输出 mp4。采用八角色 Agent 流水线（Writer/Director/Producer 等），通过一致性契约交接；带 LLM 网关（DeepSeek→MiniMax 自动回退）、12+ 媒体引擎路由、多引擎竞速与低于 70 分镜头自动重生成机制。支持长篇小说自动分集、实时多人协作时间线与导演级逐段重拍，媒体引擎与 LLM 均可自带。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八角色多 Agent 流水线以一致性契约逐段交接生成短剧
- LLM 网关支持 DeepSeek→MiniMax 零代码回退，12+ 媒体引擎经单一路由接入
- Vision-Audit 重试循环与多引擎竞速（Seedance/Kling/Veo/Vidu）
- 逐段重拍与逐帧检查，支持分段局部重生成并保持时长不变

## 适用场景

- 从一句话生成带配音与口型同步的完整短剧成片
- 将长篇小说自动拆分为多集短剧系列
- 团队像 Figma 一样实时协作编辑影片时间线
- 只对某一两秒镜头做局部重拍而不重生成整段

## 场景标签

`多智能体` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One sentence in. A finished short-form drama out — script, cast, storyboards, voiceover, timeline, mp4.
> L45: It works because it doesn't try to be one giant model. It's an **honest multi-agent pipeline** where each role (Wri
> L60:  **System architecture** — five layers, top to bottom. The **Director** threads control across the seven pipeline a

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/wind-comic 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 707 --> 853
    line [719, 720, 721, 722, 725, 726, 727, 728, 729, 740, 756, 762, 776, 790, 797, 811, 832, 835, 839, 840, 841, 794, 796]
```

2026-11-18 719 → 2026-12-17 796（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `46211b58fea5` · [字段定义](../../DATASET.md)*
