# AtlasCloudAI/awesome-seedance-2.5-prompts-skills

⭐ 309 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) · [官网](https://www.atlascloud.ai/prompts-hub/seedance-2-5-prompt?utm_source=github&utm_campaign=awesome-seedance-2.5-prompts-skills) · 组织维护

**Seedance 2.5 视频提示词库 + 可安装的 Agent 技能**

收录 150 条 Seedance 2.5 视频生成提示词，按 33 个类别组织，附 50 个真实预览视频，每条记录类别、来源平台、作者与输入参考。同时提供可安装的 Agent Skill：将创意简报或已有提示词改写为可执行提示词，按需用 Seedream 5.0 Pro 生成分镜并自动审查质量，再经 Atlas Cloud 通道提交视频生成任务并轮询至完成。执行默认为 Seedance 2.0，仅在所选 provider 实际开放 Seedance 2.5 时切换；技能会探测模型真实可用性并报告降级。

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

- 150 条提示词、33 个类别、50 个预览视频，保留来源与作者信息
- 7 要素提示词结构：参考绑定、可见动作、空间关系、镜头、风格、音频、约束
- Universal Video Prompt Skill 输出模型无关的提示词规范，可编译到多个视频模型
- 异步任务每 2 秒轮询同一 prediction ID，超时防重复付费提交

## 适用场景

- 浏览并复制现成的 Seedance 提示词用于视频生成
- 让技能把自己的创意简报改写为生产级提示词并生成分镜
- 同一份简报跨多个视频模型复用与比较
- 通过 API key 在 Agent 对话或 CI 脚本中批量生成视频

## 场景标签

`提示工程` `视频生成` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L44: **Seedance 2.5 Skill** is the name of the installable Agent Skill in this repository. It turns a creative brief, ex
> L60: - **Generate and review video:** use the best available Seedance model, submit through the selected Atlas Cloud cha

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/awesome-seedance-2.5-prompts-skills 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 274 --> 312
    line [277, 279, 281, 282, 286, 287, 288, 290, 292, 295, 299, 301, 303, 305, 306, 307, 309, 309]
```

2026-12-02 277 → 2026-12-31 309（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `b116c9d28fb0` · [字段定义](../../DATASET.md)*
