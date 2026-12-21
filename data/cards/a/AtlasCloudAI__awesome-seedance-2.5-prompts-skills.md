# AtlasCloudAI/awesome-seedance-2.5-prompts-skills

⭐ 301 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) · [官网](https://www.atlascloud.ai/prompts-hub/seedance-2-5-prompt?utm_source=github&utm_campaign=awesome-seedance-2.5-prompts-skills) · 组织维护 · 中文 README

**Seedance 2.5 视频提示词库与可安装的视频生成 Agent Skill**

仓库分两部分：一是策展的 Seedance 2.5 视频提示词库（150 条、33 个类别、50 个真实预览视频），每条保留类别、来源、作者与预览链接；二是可安装的 Agent Skill（npx skills add），将创意简报改写为生产级提示词，需要时用 Seedream 5.0 Pro 生成分镜图并自动审查，再通过 Atlas Cloud 通道提交视频生成并轮询结果。执行默认使用 Seedance 2.0，仅在所选服务商实际开放 Seedance 2.5 时切换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 150 条提示词按 33 个类别组织，附 50 个预览视频与来源溯源
- npx skills add 安装三个 Skill：工作流、通用视频提示词、Atlas Cloud 执行
- 模型无关的提示词规范（Universal Video Prompt Skill）可跨模型编译同一简报
- 异步任务以同一 prediction ID 每 2 秒轮询，避免重复付费提交

## 适用场景

- 查找带真实预览参考的 Seedance 视频提示词
- 让 Agent 把创意简报改写为结构化的视频生成提示词并提交生成
- 需要跨多个视频模型复用同一份提示词规范

## 场景标签

`提示工程` `视频生成` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L1: # 🎬 Awesome Seedance 2.5 Prompts + Seedance 2.5 Skill
> L9: A curated library of Seedance 2.5 video prompts plus **Seedance 2.5 Skill**, an installable Agent Skill that improve
> L51: npx skills add AtlasCloudAI/awesome-seedance-2.5-prompts-skills --skill seedance-2-5-skill

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/awesome-seedance-2.5-prompts-skills 星数(近 16 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 272 --> 303
    line [274, 275, 276, 277, 279, 281, 282, 286, 287, 288, 290, 292, 295, 299, 301, 301]
```

2026-11-22 274 → 2026-12-21 301（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dc71fedc4d88` · [字段定义](../../DATASET.md)*
