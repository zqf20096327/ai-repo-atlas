# AtlasCloudAI/awesome-seedance-2.5-prompts-skills

⭐ 307 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) · [官网](https://www.atlascloud.ai/prompts-hub/seedance-2-5-prompt?utm_source=github&utm_campaign=awesome-seedance-2.5-prompts-skills) · 组织维护 · 中文 README

**Seedance 2.5 视频提示词库与可安装的提示词/分镜 Agent Skill**

仓库分两部分：一是收录 150 条 Seedance 视频提示词的策展库，覆盖 33 个类别、附带 50 个真实预览视频，每条保留类别、来源平台、作者与出处链接；二是可安装的 Agent Skill，将创意简报或现有提示词加工为生产级提示词，按需用 Seedream 5.0 Pro 生成分镜图并自动质检，再经 Atlas Cloud 通道提交生成、按任务轮询并审查结果。Skill 会先探测模型实际可用性，Seedance 2.5 未上线时回退到 Seedance 2.0。经 npx 安装，执行需 Atlas Cloud API key。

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

- 150 条提示词、33 个类别、50 个预览视频，每条保留来源与出处
- 七段式提示词结构：参考绑定/动作/空间/镜头/风格/音频/约束
- 通用视频提示词 Skill 支持跨模型规格编译与能力降级报告
- 异步任务按同一 prediction ID 每 2 秒轮询，防止重复付费提交

## 适用场景

- 查找和复制带真实预览的 Seedance 视频提示词
- 让 Agent Skill 把简报改写成生产级视频提示词并生成分镜
- 同一创意简报需要在不同视频模型间迁移时使用通用提示词 Skill

## 场景标签

`视频生成` `提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L9: A curated library of Seedance 2.5 video prompts plus **Seedance 2.5 Skill**, an installable Agent Skill that improve
> L44: **Seedance 2.5 Skill** is the name of the installable Agent Skill in this repository. It turns a creative brief, ex
> L138: |Total Prompts|**150**|

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/awesome-seedance-2.5-prompts-skills 星数(近 17 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 274 --> 310
    line [277, 279, 281, 282, 286, 287, 288, 290, 292, 295, 299, 301, 303, 305, 306, 307, 307]
```

2026-11-30 277 → 2026-12-29 307（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `bae9252eaf8e` · [字段定义](../../DATASET.md)*
