# AtlasCloudAI/awesome-seedance-2.5-prompts-skills

⭐ 305 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) · [官网](https://www.atlascloud.ai/prompts-hub/seedance-2-5-prompt?utm_source=github&utm_campaign=awesome-seedance-2.5-prompts-skills) · 组织维护 · 中文 README

**给视频创作者的 Seedance 2.5 提示词库与可安装 Agent Skill**

包含两部分：一是 150 条经整理的 Seedance 2.5 视频提示词库，按 33 个类别组织，附 50 个真实预览视频及来源、作者、出处链接等溯源信息；二是可安装的 Seedance 2.5 Agent Skill，将创意简报或参考素材转化为成品提示词，按需用 Seedream 5.0 Pro 生成分镜图并自动审查，再经 Atlas Cloud 通道提交视频生成并轮询结果。另附 Universal Video Prompt Skill 用于跨模型通用提示词规格。执行依赖 Atlas Cloud API key；Seedance 2.5 尚未上线，默认执行模型为 Seedance 2.0。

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

- 150 条提示词、33 个类别、50 个预览视频，每条保留作者与出处链接
- 可安装的 Agent Skill：优化提示词、分镜规划与自动质量审查、提交生成并轮询任务
- Universal Video Prompt Skill 将模型无关的提示词规格编译到实际可调用的视频模型
- 异步任务每 2 秒按同一 prediction ID 轮询，防止重复付费提交

## 适用场景

- 按类别浏览并复制带预览的 Seedance 视频提示词
- 让 Skill 把我的创意简报改写成指定时长、画幅、参考图的成品提示词
- 需要多镜头规划时自动生成分镜图并审查质量
- 同一简报需在多个视频模型间切换或对比时使用通用规格

## 场景标签

`提示工程` `视频生成` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L9: A curated library of Seedance 2.5 video prompts plus **Seedance 2.5 Skill**, an installable Agent Skill that improve
> L58: - **Improve prompts:** turn an idea, an existing prompt, or reference assets into a clearer production-ready Seedan
> L138: |Total Prompts|**150**|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `717aa27de775` · [字段定义](../../DATASET.md)*
