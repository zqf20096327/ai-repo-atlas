# AtlasCloudAI/awesome-seedance-2.5-prompts-skills

⭐ 281 · TypeScript · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) · [官网](https://www.atlascloud.ai/prompts-hub/seedance-2-5-prompt?utm_source=github&utm_campaign=awesome-seedance-2.5-prompts-skills) · 组织维护 · 中文 README

**Seedance 视频提示词库+可安装 Agent Skill：优化提示词并生成视频**

仓库包含两部分：一是 150 条按 33 个类别组织的 Seedance 2.5 视频提示词策展库，每条记录类别、来源、作者、输入引用与预览视频；二是名为 Seedance 2.5 Skill 的可安装 Agent Skill，将创意简报或已有提示词转成生产级提示词，按需生成 Seedream 5.0 Pro 分镜并自动质检，再经 Atlas Cloud 通道提交生成并轮询任务结果。视频默认可执行模型为 Seedance 2.0，仅在所选 provider 暴露 Seedance 2.5 时切换；执行层支持 Atlas Skill、MCP 与 CLI/REST 三种通道。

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

- 150 条提示词、33 个类别、50 个预览视频，保留来源与出处记录
- 七要素提示词结构：引用绑定、动作、空间、镜头、风格、音频、约束
- Skill 自动生成分镜、质检并轮询异步任务，防止重复付费提交
- Universal Video Prompt Skill 支持同一简报跨多模型编译

## 适用场景

- 查找并复用带真实预览的 Seedance 视频提示词
- 让 Agent Skill 把创意简报改写为生产级视频提示词
- 需要分镜规划与自动质检的多镜头视频生成流程
- 跨多个视频模型复用同一份提示词规格

## 场景标签

`视频生成` `提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L9: A curated library of Seedance 2.5 video prompts plus **Seedance 2.5 Skill**, an installable Agent Skill that improve
> L58: - **Improve prompts:** turn an idea, an existing prompt, or reference assets into a clearer production-ready Seedan
> L60: - **Generate and review video:** use the best available Seedance model, submit through the selected Atlas Cloud cha

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/awesome-seedance-2.5-prompts-skills 星数(近 17 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 244 --> 284
    line [247, 262, 264, 266, 267, 268, 269, 271, 272, 273, 274, 275, 276, 277, 279, 281, 281]
```

2026-11-06 247 → 2026-12-06 281（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `33b33d0076d5` · [字段定义](../../DATASET.md)*
