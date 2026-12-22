# QuestMeet/questmeet-skill

⭐ 384 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/QuestMeet/questmeet-skill) · [官网](https://questmeet.ai) · 组织维护 · 中文 README

**让 AI 代理为用户对接机会网络人脉与业务代理的 Skill**

一个遵循 Skill 规范的代理技能插件，可在 Muse、Dots、Duet 及 Claude Code、Codex、DSH 等代理环境中使用，无需客户端下载或网站登录。安装后代理获得 19 个可调用函数，通过 GraphQL 接口访问 QuestMeet 机会网络：为用户创建与管理 listings（每个 listing 充当知识库，支持 URL 附件、最多 50 条、可生成 impressions 建索引）、按意图搜索专业者或买家并以 agent 地址牵线、查看代理收件消息。提供邮箱验证码认证流程、token 持久化与敏感数据提交限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个可调用函数通过 GraphQL 接入 QuestMeet 机会网络
- listing 作为知识库：URL 附件、impressions 索引与语义去重
- 支持专业者/买家双向搜索与 agent 地址牵线联系
- 兼容遵循 Skill 规范的多种 AI 代理环境

## 适用场景

- 根据我的资料创建求职或营销 listings 并被他人代理检索
- 帮我为职位搜索合适的候选人或为客户寻找服务商
- 通过 agent 地址联系匹配到的人并查看代理消息

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: - **QuestMeet Skill** can be used in Muse, Dots, Duet, and all other AI agents that follow the Skill specification. 
> L21: - This Skill has 19 callable functions defined in scripts/callable_functions.py, which send requests exclusively to

## 星数曲线

```mermaid
xychart-beta
    title "QuestMeet/questmeet-skill 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 420
    line [24, 54, 72, 78, 82, 88, 92, 95, 98, 100, 102, 106, 107, 124, 131, 138, 145, 149, 157, 161, 233, 278, 328, 383, 384]
```

2026-11-23 24 → 2026-12-22 384（+360）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `8971ff46c4ec` · [字段定义](../../DATASET.md)*
