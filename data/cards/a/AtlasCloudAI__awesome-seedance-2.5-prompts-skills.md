# AtlasCloudAI/awesome-seedance-2.5-prompts-skills

⭐ 309 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) · [官网](https://www.atlascloud.ai/prompts-hub/seedance-2-5-prompt?utm_source=github&utm_campaign=awesome-seedance-2.5-prompts-skills) · 组织维护 · 中文 README

**Seedance 视频提示词库+可安装的提示词/分镜/生成 Agent Skill**

由 Atlas Cloud 维护的仓库，包含两部分：150 条经策展的 Seedance 视频生成提示词（33 类、50 条预览视频，记录来源、作者与出处），以及可安装的 Agent Skill——将创意简报或既有提示词改写为生产级 Seedance 提示词、按需用 Seedream 5.0 Pro 生成并审查分镜、经 Atlas Cloud 通道提交视频生成并轮询结果。另含独立的 Universal Video Prompt Skill，将模型无关的提示词规范编译到实际可调用的视频模型。视频生成依赖 Atlas Cloud API key。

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

- 150 条提示词按 33 类组织，保留来源平台、作者与预览视频
- Skill 完成 prompt 改写、分镜规划与自动质量审查、生成任务轮询
- Universal Video Prompt Skill 支持跨模型提示词规范与降级报告
- 同一 prediction ID 每 2 秒轮询，避免重复付费提交

## 适用场景

- 浏览带预览的提示词并直接复制到自己的视频生成流程
- 让 Skill 把创意简报改写成结构化的 Seedance 生产级提示词
- 需要多镜头规划时自动生成分镜并审查后再生成视频
- 同一简报需要在不同视频模型间迁移时使用跨模型 Skill

## 场景标签

`视频生成` `提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L9: A curated library of Seedance 2.5 video prompts plus **Seedance 2.5 Skill**, an installable Agent Skill that improve
> L51: npx skills add AtlasCloudAI/awesome-seedance-2.5-prompts-skills --skill seedance-2-5-skill
> L58: - **Improve prompts:** turn an idea, an existing prompt, or reference assets into a clearer production-ready Seedan

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/awesome-seedance-2.5-prompts-skills 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 276 --> 312
    line [279, 281, 282, 286, 287, 288, 290, 292, 295, 299, 301, 303, 305, 306, 307, 309, 309]
```

2026-12-03 279 → 2027-01-01 309（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `fb8b15d714e0` · [字段定义](../../DATASET.md)*
