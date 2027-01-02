# FreeCreateApp/awesome-ai-video-prompts

⭐ 24 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/FreeCreateApp/awesome-ai-video-prompts) · [官网](https://freecreateapp.github.io/awesome-ai-video-prompts/) · 个人维护 · 中文 README

**为 AI 视频生成者整理多模型提示词库与格式转换 CLI**

双层结构的视频生成提示词资源库：第一层为 90 条手写提示词，对 10 个场景分别在 9 个视频模型上原生撰写并排对比；第二层从 10 个 MIT 许可的开源合集导入 2509 条提示词，保留来源、许可与原始置信分级，导入器只接受 MIT/Apache/CC0/CC BY 许可。附零依赖 Node CLI（要求 node>=18），提供跨模型格式翻译、结构统计与提示词解剖查看，构建可确定性复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 90 条提示词按 10 场景对 9 模型原生撰写并排 diff
- 2509 条导入提示词保留来源、许可与上游置信分级
- 零运行时依赖 CLI：跨模型翻译、语料统计、单条提示词解剖
- 导入管线有许可门禁与拒绝记录，构建字节级可复现

## 适用场景

- 查找特定视频模型的原生格式提示词写法
- 把 Sora 2 提示词迁移到 Kling 等其他模型格式
- 基于 2509 条语料分析各模型提示词的结构差异

## 场景标签

`视频生成` `精选清单` · 领域:内容生成

## 证据(README 行号)

> L5: **Two layers: 90 hand-written prompts that diff the same scene across nine models, and 2509 attributed prompts impor
> L45: **Layer 2 — imported.** 2509 prompts pulled from ten MIT-licensed open-source
> L49: > **No API keys. No accounts. No build step to consume the data. `node >= 18`.**

## 星数曲线

```mermaid
xychart-beta
    title "FreeCreateApp/awesome-ai-video-prompts 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 15 --> 24
    line [16, 23, 23]
```

2026-12-30 16 → 2027-01-02 23（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b9bbac6679a0` · [字段定义](../../DATASET.md)*
