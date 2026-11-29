# AtlasCloudAI/awesome-seedance-2.5-prompts-skills

⭐ 277 · TypeScript · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) · [官网](https://www.atlascloud.ai/prompts-hub/seedance-2-5-prompt?utm_source=github&utm_campaign=awesome-seedance-2.5-prompts-skills) · 组织维护 · 中文 README

**Seedance 视频提示词库 + 可安装 Agent Skill 生成视频**

由 Atlas Cloud 维护的仓库，包含两部分：一是 150 条按 33 个类别组织的 Seedance 视频提示词策展库，每条保留来源、作者与预览视频（50 个）；二是可安装的 Agent Skill，按 7 段结构改进提示词、在需要时用 Seedream 5.0 Pro 生成并审查分镜，通过 Atlas Cloud 通道提交视频生成并轮询任务。可执行视频默认使用 Seedance 2.0，仅在所选提供商实际暴露 Seedance 2.5 时切换；另提供模型无关的 Universal Video Prompt Skill 用于跨模型工作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 150 条提示词、33 类别、50 个真实预览视频，含来源与作者溯源
- 可安装 Agent Skill：改进提示词、生成并自动审查分镜、提交并轮询视频生成任务
- Universal Video Prompt Skill：模型无关的提示词规范，跨模型降级并报告每次降级
- 14 种语言 README 与中文工作流参考文档

## 适用场景

- 查找可复用的 Seedance 视频生成提示词并直接复制
- 把创意简报改写为生产可用的视频提示词并生成分镜
- 同一简报在多个视频模型之间切换或对比时保持提示词可移植

## 场景标签

`视频生成` `精选清单` · 领域:内容生成

## 证据(README 行号)

> L9: A curated library of Seedance 2.5 video prompts plus **Seedance 2.5 Skill**, an installable Agent Skill that improve
> L44: **Seedance 2.5 Skill** is the name of the installable Agent Skill in this repository. It turns a creative brief, ex
> L51: npx skills add AtlasCloudAI/awesome-seedance-2.5-prompts-skills --skill seedance-2-5-skill

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/awesome-seedance-2.5-prompts-skills 星数(近 20 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 244 --> 280
    line [248, 249, 250, 252, 254, 247, 262, 264, 266, 267, 268, 269, 271, 272, 273, 274, 275, 276, 277, 277]
```

2026-10-27 248 → 2026-11-29 277（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `02358ee89af4` · [字段定义](../../DATASET.md)*
