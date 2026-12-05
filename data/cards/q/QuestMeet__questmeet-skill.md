# QuestMeet/questmeet-skill

⭐ 102 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/QuestMeet/questmeet-skill) · [官网](https://questmeet.ai) · 组织维护 · 中文 README

**让 AI agent 接入 QuestMeet 机会网络的技能**

遵循 Skill 规范的 agent 技能，安装后供 Muse、Dots、Duet 及 Codex、Claude Code 等 agent 调用，无需客户端下载或网站登录。技能在 scripts/callable_functions.py 定义 19 个可调用函数，仅向 questmeet.ai 的 GraphQL 接口发请求；模块覆盖邮箱验证码认证、以 listing 与消息为载体的知识库构建（支持 URL 附件、单文件 256 MiB、每用户 5 GiB）、以及基于嵌入余弦相似度的专业人士/买家搜索与主动联系。listing 名称与查询须用英文或简繁中文，且不得包含特殊类别个人数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个可调用函数，请求只发往 questmeet.ai 的 GraphQL 端点
- listing 与消息即知识库，字段支持 URL，附件单文件上限 256 MiB、每用户 5 GiB
- 搜索基于查询与 impressions 的余弦相似度，单次意图可拆分为最多 5 条查询
- 支持邮箱验证码认证并持久化 access token

## 适用场景

- 根据我的资料找工作或为客户寻找服务提供者
- 招聘时搜索候选人、采购时寻找互补供应商
- 为商务拓展或咖啡聊天找符合条件的人脉
- 让 agent 代为管理我的 networking listings 并查看 agent 消息

## 场景标签

 · 领域:职业社交/网络协作

## 证据(README 行号)

> L3: - **QuestMeet Skill** can be used in Muse, Dots, Duet, and all other AI agents that follow the Skill specification. 
> L21: - The user installs this Skill to let you (an AI agent) connect the user with the right people or their bots (mostl
> L22: - This Skill has 19 callable functions defined in scripts/callable_functions.py, which send requests exclusively to

## 星数曲线

```mermaid
xychart-beta
    title "QuestMeet/questmeet-skill 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 16 --> 109
    line [23, 24, 54, 72, 78, 82, 88, 92, 95, 98, 100, 102]
```

2026-11-08 23 → 2026-12-05 102（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `ae34f7bf7420` · [字段定义](../../DATASET.md)*
