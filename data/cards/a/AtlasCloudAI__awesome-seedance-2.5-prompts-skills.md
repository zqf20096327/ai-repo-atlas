# AtlasCloudAI/awesome-seedance-2.5-prompts-skills

⭐ 303 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) · [官网](https://www.atlascloud.ai/prompts-hub/seedance-2-5-prompt?utm_source=github&utm_campaign=awesome-seedance-2.5-prompts-skills) · 组织维护

**Seedance 2.5 提示词库与可安装的视频生成 Agent Skill**

仓库包含两部分：一是 150 条按 33 类组织的 Seedance 2.5 视频提示词精选，每条保留分类、来源、作者、输入引用与预览视频（共 50 个预览）；二是可安装的 Agent Skill，将创意简报或已有提示词转为生产级提示词，按需用 Seedream 5.0 Pro 生成并审查分镜，再通过 Atlas Cloud 通道提交、轮询视频生成任务。安装方式为 npx skills add，含 Seedance 专用 Skill 与可独立使用的跨模型 Universal Video Prompt Skill。Seedance 2.5 尚未上线，默认执行模型为 Seedance 2.0。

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

- 150 条提示词、33 个分类、50 个真实预览视频，保留来源与作者信息
- Agent Skill 提供提示词优化、分镜规划与自动质量审查流程
- Universal Video Prompt Skill 支持同一简报跨视频模型编译
- 支持 Skill、MCP、CLI/REST 三种执行通道，异步任务统一轮询防重复付费

## 适用场景

- 查找并复用带预览效果的 Seedance 视频提示词
- 在 Agent 对话中从创意简报生成视频成片
- 同一份提示词规格在不同视频模型间迁移对比

## 场景标签

`提示工程` `视频生成` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L9: A curated library of Seedance 2.5 video prompts plus **Seedance 2.5 Skill**, an installable Agent Skill that improve
> L44: **Seedance 2.5 Skill** is the name of the installable Agent Skill in this repository. It turns a creative brief, ex
> L60: - **Generate and review video:** use the best available Seedance model, submit through the selected Atlas Cloud cha

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/awesome-seedance-2.5-prompts-skills 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 273 --> 305
    line [275, 276, 277, 279, 281, 282, 286, 287, 288, 290, 292, 295, 299, 301, 303, 303]
```

2026-11-25 275 → 2026-12-24 303（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `db2dd97a040b` · [字段定义](../../DATASET.md)*
