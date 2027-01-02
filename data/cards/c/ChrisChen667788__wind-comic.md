# ChrisChen667788/wind-comic

⭐ 789 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ChrisChen667788/wind-comic) · [官网](https://github.com/ChrisChen667788/wind-comic/blob/main/docs/creator-guide.md) · 个人维护 · 中文 README

**自托管 AI 短剧/漫剧工作台：从剧本到带字幕成片**

基于 Next.js 的自托管视频制作应用，将剧本拆分为镜头，在 3D 场景中排布角色与道具，逐镜头审看后导出含对白与字幕的 MP4。核心机制包括 8 角色 agent 流水线、LLM 网关（OpenAI 兼容端点，可 3 行环境变量切换 DeepSeek/MiniMax 等）、多视频引擎竞速、Style Bible 关键帧保持角色一致性、ffmpeg 烧录真实 CJK 字幕、多轨时间线与多人协作。提供演示项目可在无 API key 下试用；实跑生成会产生供应商费用。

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

- 8-agent 流水线：剧本→对白→风格帧→角色 DNA→分镜→视频→剪辑
- LLM 网关经 OpenAI 兼容端点，3 个环境变量切换 DeepSeek/OpenAI/Claude/Qwen/本地 Ollama
- Vision-Audit 自动重生成低于阈值镜头；多引擎竞速（Seedance/Kling/Veo/Vidu）
- cref+sref+8 维角色 DNA 与冲突/反转/悬念节奏审计

## 适用场景

- 制作竖屏短剧并批量产出整季剧集
- 漫画/漫改工作室生成分镜并保持角色一致
- 内容营销团队生成 30 秒带中文硬字幕广告
- 教育者制作讲解视频并获取节奏诊断

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L6:  Block the scene in 3D, reuse cast and props, review each shot, then export an MP4 with dialogue and subtitles.
> L111: ### 1. **Multi-agent production**
> L149: ### 9. **Bring Your Own LLM**

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/wind-comic 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 755 --> 848
    line [762, 776, 790, 797, 811, 832, 835, 839, 840, 841, 794, 796, 777, 778, 779, 781, 785, 788, 787, 787]
```

2026-12-04 762 → 2027-01-02 787（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a58147f7a158` · [字段定义](../../DATASET.md)*
