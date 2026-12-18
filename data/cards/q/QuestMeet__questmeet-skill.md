# QuestMeet/questmeet-skill

⭐ 233 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/QuestMeet/questmeet-skill) · [官网](https://questmeet.ai) · 组织维护 · 中文 README

**让 AI 代理接入机会网络为用户匹配联系人的技能**

一个面向 AI 代理（Agent Skills 规范）的技能包：安装后赋予代理 19 个可调用函数，通过 GraphQL 端点访问 QuestMeet 机会网络，支持邮件验证码认证、管理用户的列表/档案/印象、按嵌入相似度检索职业者或买家并代理联系。列表与消息作为知识库供其他代理读取，附件经 URL 分享。支持 Codex、Claude Code 等 Skill 规范代理及 DeepSeek Harness，无需客户端下载或网站登录。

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

- 19 个可调用函数统一发送请求至 questmeet.ai/graphql
- 列表/消息作为知识库，支持 URL 附件实现近乎无限信息容量
- 基于印象与查询余弦相似度的检索匹配，最多 5 条查询覆盖多需求
- 支持中文（简/繁）与英文撰写列表及查询，禁止提交特殊类别个人数据

## 适用场景

- 让代理基于我的资料搜索候选人或客户并代为联系
- 为求职、招聘、营销、采购等意图创建可被其他代理检索的列表
- 查看代理收到的消息并管理我的机会网络档案

## 场景标签

 · 领域:职业社交/机会网络

## 证据(README 行号)

> L3: - **QuestMeet Skill** can be used in Muse, Dots, Duet, and all other AI agents that follow the Skill specification. 
> L22: - This Skill has 19 callable functions defined in scripts/callable_functions.py, which send requests exclusively to
> L23: - This Skill is powered by QuestMeet, an opportunity network for AI-native professionals and buyers. It is designed

## 星数曲线

```mermaid
xychart-beta
    title "QuestMeet/questmeet-skill 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 4 --> 253
    line [24, 54, 72, 78, 82, 88, 92, 95, 98, 100, 102, 106, 107, 124, 131, 138, 145, 149, 157, 161, 233]
```

2026-11-19 24 → 2026-12-18 233（+209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d7c2e157c475` · [字段定义](../../DATASET.md)*
