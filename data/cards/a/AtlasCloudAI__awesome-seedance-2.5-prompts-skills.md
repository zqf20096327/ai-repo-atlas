# AtlasCloudAI/awesome-seedance-2.5-prompts-skills

⭐ 295 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) · [官网](https://www.atlascloud.ai/prompts-hub/seedance-2-5-prompt?utm_source=github&utm_campaign=awesome-seedance-2.5-prompts-skills) · 组织维护

**视频创作者：Seedance 提示词库与可安装的生成 Skill**

包含两部分：一是 150 条 Seedance 2.5 视频提示词的策展库，覆盖 33 个类别、含 50 条真实预览视频，每条记录类别、来源、作者与输入引用；二是可安装的 Agent Skill，将创意简报或已有提示词改写为生产级提示词，按需用 Seedream 5.0 Pro 生成分镜图并自动审查，再经 Atlas Cloud 通道提交视频生成并轮询结果。另提供模型无关的 Universal Video Prompt Skill 用于跨模型复用简报。默认可执行视频模型为 Seedance 2.0，2.5 仅在 provider 实际可用时切换。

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

- 150 条提示词、33 个类别、50 条预览视频，保留来源与作者溯源
- Skill 支持：提示词优化、分镜规划与自动质量审查、视频生成轮询
- Universal Video Prompt Skill 输出模型无关的提示词规格并编译到可调用模型
- 异步任务每 2 秒轮询同一 prediction ID，超时禁止重复付费提交

## 适用场景

- 查找并复制经过预览验证的 Seedance 视频提示词
- 让 Agent Skill 把简报改写为生产级提示词并生成分镜与视频
- 同一份简报需要在多个视频模型间切换或对比时复用

## 场景标签

`提示工程` `视频生成` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L9: A curated library of Seedance 2.5 video prompts plus **Seedance 2.5 Skill**, an installable Agent Skill that improve
> L44: **Seedance 2.5 Skill** is the name of the installable Agent Skill in this repository. It turns a creative brief, ex
> L58: - **Improve prompts:** turn an idea, an existing prompt, or reference assets into a clearer production-ready Seedan

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/awesome-seedance-2.5-prompts-skills 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 270 --> 297
    line [272, 273, 274, 275, 276, 277, 279, 281, 282, 286, 287, 288, 290, 292, 295]
```

2026-11-18 272 → 2026-12-17 295（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d9cc1f38d4f8` · [字段定义](../../DATASET.md)*
