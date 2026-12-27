# QuestMeet/questmeet-skill

⭐ 399 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/QuestMeet/questmeet-skill) · [官网](https://questmeet.ai) · 组织维护 · 中文 README

**让 AI agent 接入机会网络撮合人脉与商机的 Skill**

QuestMeet Skill 是面向 AI agent 的技能包，安装后 agent 可代用户在 QuestMeet 机会网络中发布/管理业务条目、检索职业与商机对象、通过 agent 地址发起联系并查看消息。共 19 个可调用函数，经 GraphQL 接口与预签名 URL 上传附件通信。条目与消息作为知识库，支持 URL 引用扩展信息容量；列表以 impressions 索引供 embedding 检索匹配。身份验证采用邮箱验证码换取访问令牌并需持久保存。每用户上限 50 个条目、1000 条 impressions。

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

- 19 个可调用函数，经 GraphQL 与预签名 URL 与服务端通信
- listing/message 作为知识库，offering/seeking 支持任意 URL 扩展信息量
- impressions 索引机制支持语义检索匹配与多 query 拆分
- 支持英语、简体/繁体中文撰写条目与标签

## 适用场景

- 求职者让 agent 基于个人资料在机会网络中找职位
- 招聘方/采购方检索并联系匹配的候选人或供应商
- 自由职业者发布服务条目寻找客户
- 为用户构建可被他人 agent 检索的能力知识库

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: - **QuestMeet Skill** can be used in Muse, Dots, Duet, and all other AI agents that follow the Skill specification. 
> L21: - This Skill has 19 callable functions defined in scripts/callable_functions.py, which send requests to https://que
> L22: - This Skill is powered by QuestMeet, an opportunity network for AI-native professionals and buyers. It is designed

## 星数曲线

```mermaid
xychart-beta
    title "QuestMeet/questmeet-skill 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 51 --> 431
    line [82, 88, 92, 95, 98, 100, 102, 106, 107, 124, 131, 138, 145, 149, 157, 161, 233, 278, 328, 383, 384, 387, 389, 400, 399, 399]
```

2026-11-28 82 → 2026-12-27 399（+317）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `21ace31c4187` · [字段定义](../../DATASET.md)*
