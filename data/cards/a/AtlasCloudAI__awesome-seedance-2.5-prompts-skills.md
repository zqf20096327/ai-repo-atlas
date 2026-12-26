# AtlasCloudAI/awesome-seedance-2.5-prompts-skills

⭐ 306 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) · [官网](https://www.atlascloud.ai/prompts-hub/seedance-2-5-prompt?utm_source=github&utm_campaign=awesome-seedance-2.5-prompts-skills) · 组织维护

**面向视频创作者的 Seedance 2.5 提示词库与可安装 Agent Skill**

收录 150 条 Seedance 视频生成提示词、33 个分类、50 个预览视频，每条保留分类、来源平台、作者与源链接；同时提供可安装的 Seedance 2.5 Skill，将创意简报或已有提示词转为可执行的生产级提示词，按需用 Seedream 5.0 Pro 生成分镜图并自动审查，再通过 Atlas Cloud 通道提交视频生成任务并轮询结果。可执行视频默认模型为 Seedance 2.0，仅当所选服务商暴露 Seedance 2.5 时切换；Skill 会实际校验模型可用性。另含跨模型的 Universal Video Prompt Skill。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 150 条提示词、33 个分类、50 个真实预览视频，保留完整来源信息
- 可安装 Agent Skill：提示词优化、分镜规划与自动审查、视频生成与结果检查
- Universal Video Prompt Skill 支持一份提示词规格编译到多个视频模型
- 异步任务按同一 prediction ID 每 2 秒轮询，防止重复付费提交

## 适用场景

- 浏览并复用带预览的 Seedance 视频提示词
- 让 Skill 把我的创意简报改写为可执行的视频提示词
- 在多个视频模型间复用同一份提示词规格做对比
- 通过 API 通道批量提交与轮询视频生成任务

## 场景标签

`提示工程` `视频生成` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L9: A curated library of Seedance 2.5 video prompts plus **Seedance 2.5 Skill**, an installable Agent Skill that improve
> L44: **Seedance 2.5 Skill** is the name of the installable Agent Skill in this repository. It turns a creative brief, ex
> L58: - **Improve prompts:** turn an idea, an existing prompt, or reference assets into a clearer production-ready Seedan

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/awesome-seedance-2.5-prompts-skills 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 274 --> 307
    line [276, 277, 279, 281, 282, 286, 287, 288, 290, 292, 295, 299, 301, 303, 305, 305]
```

2026-11-27 276 → 2026-12-26 305（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3c01d857aa25` · [字段定义](../../DATASET.md)*
