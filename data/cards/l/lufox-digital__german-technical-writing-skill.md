# lufox-digital/german-technical-writing-skill

⭐ 11 · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/lufox-digital/german-technical-writing-skill) · 组织维护

**面向德语技术写作者的 Agent Skill：规范德语技术语域**

一个遵循 Anthropic 开放的 Agent Skills 标准的技能包，内容为 Markdown 形式的德语技术写作规范：收录约 60 个英语借词类反模式、各技术领域（Git、CI/CD、HTTP 等）的规范德语术语表、语体规则（现在时、非人称、句长与复合名词规则）以及 Jira/Wiki/团队聊天等不同产物的写作约定，附 8 组正误对照示例。当撰写超过一句的德语散文时在支持的 agent 中自动触发。仓库不含可执行代码，仅含校验脚本与评测数据。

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

- 约 60 个英语借词反模式清单与规范德语术语替换
- Jira 工单描述/评论、内部 Wiki、团队聊天等产物的分类写作约定
- 兼容 Claude Code、Cursor、GitHub Copilot 等 Agent Skills 兼容平台
- 仓库不含可执行代码，仅 Markdown 与 evals.json 及校验脚本

## 适用场景

- 撰写面向德语同事的 Jira 工单与评论
- 维护内部德语 Wiki 与规格文档
- 向德语团队发送规范的技术沟通消息

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-plat
> L17: > Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills sp
> L122: The repository ships no executable code: the skill is Markdown prose plus `evals/evals.json`, and `SKILL.md` reque

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/german-technical-writing-skill 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-17", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-14 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `9dc65ad80a0e` · [字段定义](../../DATASET.md)*
