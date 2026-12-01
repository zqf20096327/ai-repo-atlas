# AtlasCloudAI/awesome-seedance-2.5-prompts-skills

⭐ 277 · TypeScript · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) · [官网](https://www.atlascloud.ai/prompts-hub/seedance-2-5-prompt?utm_source=github&utm_campaign=awesome-seedance-2.5-prompts-skills) · 组织维护

**Seedance 2.5 视频提示词库与可安装的 Agent Skill**

包含两部分：一是收录 150 条 Seedance 视频生成提示词的策展清单，按 33 个类别组织，附 50 个真实预览视频与来源标注（类别、作者、平台）；二是可安装的 Seedance 2.5 Agent Skill，通过 npx 安装后可优化提示词、按需用 Seedream 5.0 Pro 生成分镜并自动审查、经 Atlas Cloud 通道提交视频生成任务并轮询结果。Skill 分为工作流层与执行适配层，模型默认执行 Seedance 2.0，仅在所选服务商暴露 Seedance 2.5 时切换。限制：Seedance 2.5 尚未发布，能力属官方公告而非普遍 API 参数。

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

- 150 条提示词按 33 类组织，附 50 个预览视频与来源溯源记录
- npx 可安装的 Agent Skill：提示词优化、分镜规划与自动审查、视频生成执行
- Universal Video Prompt Skill 支持一套提示词规格跨视频模型编译
- 工作流层与执行适配层分离，异步任务按同一 prediction ID 每 2 秒轮询

## 适用场景

- 查找和复用带真实预览的 Seedance 视频提示词
- 让 Agent Skill 把创意简报改写为生产级视频提示词
- 需要多镜头规划时自动生成分镜并审查质量
- 在多个视频生成模型间保持同一份简报可迁移

## 场景标签

`视频生成` `精选清单` `提示工程` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L44: **Seedance 2.5 Skill** is the name of the installable Agent Skill in this repository. It turns a creative brief, ex
> L58: - **Improve prompts:** turn an idea, an existing prompt, or reference assets into a clearer production-ready Seedan
> L138: |Total Prompts|**150**|

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/awesome-seedance-2.5-prompts-skills 星数(近 20 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-01"]
    y-axis "stars" 244 --> 280
    line [248, 249, 250, 252, 254, 247, 262, 264, 266, 267, 268, 269, 271, 272, 273, 274, 275, 276, 277, 277]
```

2026-10-29 248 → 2026-12-01 277（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `4a363a036262` · [字段定义](../../DATASET.md)*
