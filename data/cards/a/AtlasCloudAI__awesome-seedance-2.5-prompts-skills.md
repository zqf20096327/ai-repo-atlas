# AtlasCloudAI/awesome-seedance-2.5-prompts-skills

⭐ 281 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) · [官网](https://www.atlascloud.ai/prompts-hub/seedance-2-5-prompt?utm_source=github&utm_campaign=awesome-seedance-2.5-prompts-skills) · 组织维护

**视频提示词库+可安装 Agent Skill：优化提示词并生成视频**

包含两部分：一是 150 条 Seedance 2.5 视频生成提示词的策展库，按 33 个类别组织，附 50 个真实预览视频，每条保留类别、来源平台、作者与出处链接；二是可安装的 Agent Skill，将创意简报或已有提示词转化为生产级提示词，需要时用 Seedream 5.0 Pro 生成并审查分镜，再经 Atlas Cloud 通道提交视频生成并轮询结果。默认可执行视频模型为 Seedance 2.0，仅在所选 provider 已开放时切换到 Seedance 2.5。使用需获取 Atlas Cloud API key。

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

- 150 条提示词、33 类别、50 个预览视频，含来源与出处记录
- 可安装的 Seedance 2.5 Skill：提示词优化、分镜规划与审查、视频生成闭环
- Universal Video Prompt Skill 支持模型无关的提示词规格编译到多个视频模型
- Skill 运行时探测模型实际可用性而非默认 Seedance 2.5 可调用

## 适用场景

- 为视频生成项目查找并复制经过整理的提示词
- 让 Agent Skill 把创意简报改写为结构化视频提示词并生成视频
- 在多个视频模型之间复用同一份提示词规格

## 场景标签

`提示工程` `视频生成` `精选清单` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L9: A curated library of Seedance 2.5 video prompts plus **Seedance 2.5 Skill**, an installable Agent Skill that improve
> L51: npx skills add AtlasCloudAI/awesome-seedance-2.5-prompts-skills --skill seedance-2-5-skill
> L138: |Total Prompts|**150**|

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/awesome-seedance-2.5-prompts-skills 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-07"]
    y-axis "stars" 244 --> 284
    line [247, 262, 264, 266, 267, 268, 269, 271, 272, 273, 274, 275, 276, 277, 279, 281, 281]
```

2026-11-07 247 → 2026-12-07 281（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `27b303986c8b` · [字段定义](../../DATASET.md)*
