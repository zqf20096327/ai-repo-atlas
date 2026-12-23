# OpenMontageInc/OpenMontage

⭐ 90,437 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/OpenMontageInc/OpenMontage) · [官网](https://openmontage.video/) · 组织维护

**把自然语言提示交给 AI 编码助手，生成完整视频的开源制作系统**

OpenMontage 是一个以流水线驱动的视频制作系统：用户在 Claude Code、Cursor、Copilot 等 AI 编码助手中用自然语言描述需求，系统依次执行调研、脚本撰写、图像生成、配音、字幕烧录、编辑与最终渲染。机制上通过 pipeline_defs 定义流程、工具注册表发现能力、按 7 个维度为每次 provider 选择打分并留下可审计决策日志；Backlot 本地看板实时展示制作进度，并设置分镜与脚本的创意审批门。可选配 API key 扩展工具，零 key 也可出片；带 GPU 可解锁本地视频生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 YouTube/Shorts/Reel/TikTok 或本地片段作为参考视频生成制作方案
- Backlot 本地看板实时展示流水线阶段、资产与每项花费
- 渲染前多点自检：ffprobe 校验、帧采样、音频电平、字幕检查
- 零 API key 开箱可用，GPU 环境可启用 wan2.2/hunyuan/ltx2 等本地视频生成模型

## 适用场景

- 用一句描述生成动画讲解片、广告、产品演示等完整视频
- 从一条参考视频出发，让系统分析节奏与风格后产出变体方案
- 在渲染前通过分镜审批门逐场景确认视觉资产
- 本地看板追踪每次制作的过程、provider 决策与成本

## 场景标签

`视频生成` `图像生成` `语音合成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L36: Turn your AI coding assistant into a full video production studio. Describe what you want in plain language — your 
> L168: That's it. The agent researches your topic with live web search, generates AI images, writes and narrates the scri
> L185:  OpenMontage is pipeline-driven. Real work goes through `pipeline_defs/`, stage director skills in `skills/pipelin

## 星数曲线

```mermaid
xychart-beta
    title "OpenMontageInc/OpenMontage 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 81588 --> 91241
    line [82392, 82731, 83324, 83640, 83853, 84041, 84277, 84667, 85027, 85322, 85556, 85722, 85915, 86217, 86701, 86939, 87086, 87251, 87452, 88265, 88791, 89273, 89486, 89707, 89966, 90226, 90437]
```

2026-11-24 82,392 → 2026-12-23 90,437（+8,045）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `75320abdcce4` · [字段定义](../../DATASET.md)*
