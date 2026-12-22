# AtlasCloudAI/awesome-seedance-2.5-prompts-skills

⭐ 301 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) · [官网](https://www.atlascloud.ai/prompts-hub/seedance-2-5-prompt?utm_source=github&utm_campaign=awesome-seedance-2.5-prompts-skills) · 组织维护 · 中文 README

**Seedance 2.5 视频提示词库（150 条）+ 可安装的提示词优化 Agent Skill**

包含两部分：一是按 33 个类别策展的 150 条 Seedance 视频生成提示词，每条保留来源、作者与可用预览视频；二是可安装的 Agent Skill，将创意简报改写为生产可用提示词、按需生成 Seedream 5.0 Pro 分镜图并自动质检，再经 Atlas Cloud 通道提交生成、轮询任务至完成。提供模型无关的 Universal Video Prompt Skill，可将同一规范编译到可调用的视频模型并在降级时逐项报告。需 Atlas Cloud API key 才能执行生成。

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

- 150 条提示词按 33 类组织，50 条带预览视频并保留来源与作者信息
- Agent Skill 流程：提示词优化→分镜规划与质检→提交生成→结果复查
- Universal Video Prompt Skill 支持跨模型复用同一提示词规范并报告降级
- 任务每 2 秒轮询同一 prediction ID，避免重复付费生成

## 适用场景

- 查找带真实预览的 Seedance 视频提示词参考
- 把一段创意简报改写成结构化的视频生成提示词
- 多镜头视频的分镜规划与自动质量检查
- 同一简报在多个视频模型间切换复用

## 场景标签

`提示工程` `视频生成` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L1: # 🎬 Awesome Seedance 2.5 Prompts + Seedance 2.5 Skill
> L44: **Seedance 2.5 Skill** is the name of the installable Agent Skill in this repository. It turns a creative brief, ex
> L138: |Total Prompts|**150**|

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/awesome-seedance-2.5-prompts-skills 星数(近 16 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 272 --> 303
    line [274, 275, 276, 277, 279, 281, 282, 286, 287, 288, 290, 292, 295, 299, 301, 301]
```

2026-11-23 274 → 2026-12-22 301（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9d9cf46c94df` · [字段定义](../../DATASET.md)*
