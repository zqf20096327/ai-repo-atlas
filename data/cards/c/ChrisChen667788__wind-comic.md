# ChrisChen667788/wind-comic

⭐ 787 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ChrisChen667788/wind-comic) · [官网](https://github.com/ChrisChen667788/wind-comic/blob/main/docs/creator-guide.md) · 个人维护 · 中文 README

**自托管 AI 短剧/漫剧工作台：从剧本到成片与单镜头重拍**

以 Next.js 构建的自托管视频生产工作台，覆盖剧本拆分镜头、3D 场景排布、角色/道具复用、多轨时间线剪辑、对白配音与 CJK 字幕烧录，并支持单镜头重拍而保留其余内容。内部由 8 角色 agent 流水线、OpenAI 兼容 LLM 网关（DeepSeek→MiniMax 降级）与 12+ 媒体引擎路由组成，视觉一致性靠 Style Bible 关键帧与 cref+sref+8 维 DNA。文本生成走可替换的 chat/completions 端点，改 3 行 .env 即可切换供应商。MIT 许可，需 Node 20+，支持 docker 镜像部署。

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

- 8 角色 agent 流水线：Director/Writer/Storyboard/Video producer/Editor 等分工
- Vision-Audit 重试环（评分<70 自动重生成）与多引擎竞速（Seedance/Kling/Veo/Vidu）
- Style Bible 关键帧 + cref/sref + 8 维角色 DNA 保持跨镜头一致性
- 多轨时间线剪辑、真人声波形编辑与 Yjs 实时协作

## 适用场景

- 竖屏短剧（霸总/重生等题材）从一句话生成带字幕成片
- 漫画/漫改工作室保持角色一致性的分镜与单镜头重拍
- 内容营销团队批量产出 30 秒带品牌负向提示的广告短片
- 独立电影人用多轨时间线配音、配 BGM 并烧录字幕

## 场景标签

`视频生成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L6:  Block the scene in 3D, reuse cast and props, review each shot, then export an MP4 with dialogue and subtitles.
> L63:  **System architecture** — five layers, top to bottom. The **Director** threads control across the seven pipeline a
> L111: ### 1. **Multi-agent production**

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/wind-comic 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 748 --> 849
    line [756, 762, 776, 790, 797, 811, 832, 835, 839, 840, 841, 794, 796, 777, 778, 779, 781, 785, 788, 787, 787]
```

2026-12-03 756 → 2027-01-01 787（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b19e4e2e8dc0` · [字段定义](../../DATASET.md)*
