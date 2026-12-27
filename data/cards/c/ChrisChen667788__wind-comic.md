# ChrisChen667788/wind-comic

⭐ 781 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ChrisChen667788/wind-comic) · [官网](https://github.com/ChrisChen667788/wind-comic) · 个人维护 · 中文 README

**多 Agent AI 工作室：一句话生成完整短剧**

以多 Agent 流水线组织创作：写手、导演、制片、角色设计、分镜、配音、剪辑等 8 个角色按一致性契约交接，从一句话生成剧本、角色设定、多镜头分镜、配音、时间线与最终 mp4。提供导演控片台（3D 布景、镜头调度、布局草图）、可复用角色与 3D 模型库、实时多人协作时间线、Vision-Audit 重试与多引擎竞速。LLM 网关可切换/回退多个模型供应商，媒体引擎经统一路由接入 12+ 个；数据库双驱动（SQLite/PostgreSQL）。Node 20+ 运行，MIT 许可，提供 npm/docker/源码安装途径。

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

- 8 角色 Agent 流水线，各环节产物独立持久化且可单独重跑
- LLM 网关零代码改动回退 DeepSeek → MiniMax，12+ 媒体引擎统一路由
- 导演控片台：3D 布景、几何推导景别/机位、生成前确定性构图审计
- 多引擎竞速（Seedance/Kling/Veo/Vidu 先出合格片段者胜）与 Vision-Audit 自动重生成

## 适用场景

- 从一句话或长篇小说自动生成带分镜与配音的短剧成片
- 团队在多人时间线上协作剪辑与改写镜头
- 利用 3D 模型库与布局草图控制镜头构图后再生成

## 场景标签

`多智能体` `视频生成` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L44: It works because it doesn't try to be one giant model. It's an **honest multi-agent pipeline** where each role (Wri
> L59:  **System architecture** — five layers, top to bottom. The **Director** threads control across the seven pipeline a
> L6:  Multi-agent AI studio · reusable characters · novel→season splitting · director's control room · real-time collab ·

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/wind-comic 星数(近 20 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 717 --> 852
    line [728, 729, 740, 756, 762, 776, 790, 797, 811, 832, 835, 839, 840, 841, 794, 796, 777, 778, 779, 781]
```

2026-11-28 728 → 2026-12-27 781（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `25f23c7aae66` · [字段定义](../../DATASET.md)*
