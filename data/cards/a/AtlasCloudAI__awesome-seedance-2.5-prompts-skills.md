# AtlasCloudAI/awesome-seedance-2.5-prompts-skills

⭐ 286 · TypeScript · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) · [官网](https://www.atlascloud.ai/prompts-hub/seedance-2-5-prompt?utm_source=github&utm_campaign=awesome-seedance-2.5-prompts-skills) · 组织维护 · 中文 README

**Seedance 2.5 视频提示词库+可安装的视频生成 Agent Skill**

包含两部分：一是 150 条按 33 个类别组织的 Seedance 视频生成提示词库，附带 50 个真实预览视频，每条保留类别、来源平台、作者与来源链接等溯源信息；二是可安装的 Seedance 2.5 Agent Skill，将创意简报或参考素材转为生产级提示词，按需用 Seedream 5.0 Pro 生成分镜图并自动审查，通过 Atlas Cloud 通道提交视频生成、轮询任务并检查结果。默认可执行模型为 Seedance 2.0，仅当所选 provider 暴露 Seedance 2.5 时才切换；另有跨模型通用的 Universal Video Prompt Skill。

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

- 150 条提示词按 33 个类别组织，附 50 个预览视频与来源溯源
- Agent Skill 流程：提示词优化→分镜生成与审查→视频提交与轮询检查
- Universal Video Prompt Skill 支持一份规格编译到多个视频模型并报告降级
- 异步任务以同一 prediction ID 每 2 秒轮询，避免重复付费提交

## 适用场景

- 查找带预览的 Seedance 视频生成提示词作参考
- 让 Agent Skill 把创意简报改写为生产级视频提示词并直接生成视频
- 同一简报需要跨多个视频模型复用或对比时使用通用提示词规格

## 场景标签

`视频生成` `精选清单` · 领域:内容生成

## 证据(README 行号)

> L9: A curated library of Seedance 2.5 video prompts plus **Seedance 2.5 Skill**, an installable Agent Skill that improve
> L44: **Seedance 2.5 Skill** is the name of the installable Agent Skill in this repository. It turns a creative brief, ex
> L60: - **Generate and review video:** use the best available Seedance model, submit through the selected Atlas Cloud cha

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/awesome-seedance-2.5-prompts-skills 星数(近 15 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 266 --> 287
    line [267, 268, 269, 271, 272, 273, 274, 275, 276, 277, 279, 281, 282, 286, 286]
```

2026-11-12 267 → 2026-12-11 286（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c14731e2ee85` · [字段定义](../../DATASET.md)*
