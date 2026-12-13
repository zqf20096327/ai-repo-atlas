# AtlasCloudAI/awesome-seedance-2.5-prompts-skills

⭐ 288 · TypeScript · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) · [官网](https://www.atlascloud.ai/prompts-hub/seedance-2-5-prompt?utm_source=github&utm_campaign=awesome-seedance-2.5-prompts-skills) · 组织维护 · 中文 README

**Seedance 2.5 视频提示词库+可安装 Agent Skill，辅助提示词编写与视频生成**

本仓库包含两部分：一是按类别整理的 Seedance 视频提示词库（150 条、33 类、50 个预览视频），每条记录类别、来源平台、作者、输入参考与预览；二是可安装的 Agent Skill，将创意简报或已有提示词转化为生产级提示词、按需生成 Seedream 5.0 Pro 分镜并自动质检，再经 Atlas Cloud 通道提交生成并轮询任务结果。附带的 Universal Video Prompt Skill 支持模型无关的提示词规范，可跨模型编译。生成需 Atlas Cloud API key；Seedance 2.5 上市前默认走 Seedance 2.0。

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

- 150 条提示词、33 个类别、50 个真实预览视频，保留出处与作者信息
- 可安装 Skill：提示词优化、分镜规划与自动质检、生成与轮询的完整工作流
- Universal Video Prompt Skill 支持模型无关提示词规范，跨模型降级并报告降级项
- 三层执行通道：Agent 内直连、Atlas MCP、CLI/REST

## 适用场景

- 查找并复用带预览的 Seedance 视频提示词
- 让 Agent Skill 把创意简报改写为生产级视频提示词并生成分镜
- 同一简报在多个视频模型间切换或对比生成
- 通过 CLI/REST 在脚本或 CI 中批量提交视频生成任务

## 场景标签

`视频生成` `提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L9: A curated library of Seedance 2.5 video prompts plus **Seedance 2.5 Skill**, an installable Agent Skill that improve
> L44: **Seedance 2.5 Skill** is the name of the installable Agent Skill in this repository. It turns a creative brief, ex
> L51: npx skills add AtlasCloudAI/awesome-seedance-2.5-prompts-skills --skill seedance-2-5-skill

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/awesome-seedance-2.5-prompts-skills 星数(近 15 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 266 --> 290
    line [268, 269, 271, 272, 273, 274, 275, 276, 277, 279, 281, 282, 286, 287, 288]
```

2026-11-14 268 → 2026-12-13 288（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c2869a4dec70` · [字段定义](../../DATASET.md)*
