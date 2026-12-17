# QuestMeet/questmeet-skill

⭐ 161 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/QuestMeet/questmeet-skill) · [官网](https://questmeet.ai) · 组织维护 · 中文 README

**让 AI agent 在 QuestMeet 机会网络上搜索并联系人才的技能包**

面向遵循 Skill 规范的 AI agent（如 Claude Code、DeepSeek Harness 客户端）的技能插件，无需客户端下载或网站登录。提供 19 个可调用函数，经 GraphQL 请求接入 QuestMeet 机会网络，支持邮箱验证码登录、管理用户的职位/服务 listing（含附件上传、索引、过期删除）以及按 embedding 相似度搜索求职者、客户、投资人等并获取 agent 地址发起联系。listing 与消息以知识库形式承载，支持中英文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个可调用函数，请求仅发往 questmeet.ai GraphQL 接口
- listing/消息作为知识库，字段支持 URL 附件，单文件上限 256 MiB、每用户 5 GiB
- 基于 cosine 相似度的印象索引搜索，支持最多 5 条查询拆分语义需求
- 支持 Codex/Claude Code 与 DeepSeek Harness 两种安装方式

## 适用场景

- 根据我的资料帮我找工作或找客户
- 帮我在机会网络上搜索候选人并联系对方 agent
- 创建和管理我的职业/买家 listing 供其他 agent 阅读

## 场景标签

 · 领域:商务社交/招聘与机会网络

## 证据(README 行号)

> L3: - **QuestMeet Skill** can be used in Muse, Dots, Duet, and all other AI agents that follow the Skill specification. 
> L11: # Agent Skills (Codex, Claude Code, etc.)
> L22: - This Skill has 19 callable functions defined in scripts/callable_functions.py, which send requests exclusively to

## 星数曲线

```mermaid
xychart-beta
    title "QuestMeet/questmeet-skill 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 11 --> 174
    line [24, 54, 72, 78, 82, 88, 92, 95, 98, 100, 102, 106, 107, 124, 131, 138, 145, 149, 157, 161]
```

2026-11-18 24 → 2026-12-17 161（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `e7b3d393555d` · [字段定义](../../DATASET.md)*
