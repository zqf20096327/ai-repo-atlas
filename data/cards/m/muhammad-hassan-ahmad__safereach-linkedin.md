# muhammad-hassan-ahmad/safereach-linkedin

⭐ 10 · MIT · 推送 2026-12-09 · [GitHub](https://github.com/muhammad-hassan-ahmad/safereach-linkedin) · [官网](https://innovatorsolution.com/open-source/safereach/) · 个人维护

**给 AI agent 用的 LinkedIn 安全自动化技能：限速开发信与跟进**

以 Agent Skill（SKILL.md）形式分发的 LinkedIn 与冷邮件外联技能：用户告知目标客群后，agent 在其已登录的浏览器内按人类节奏执行建联、个性化私信与邮件、跟进、回复处理、约会议、公司主页发帖和日报。内置硬性防封限额（起步 5 邀请/天、25/周，总动作 25/天），遇 CAPTCHA 或异常提示自动停 7 天；review 模式下发信前需人工确认。本体仅 Markdown，无可执行代码，不收集密码与凭据。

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

- 硬性防封限额与 7 天自动暂停机制（CAPTCHA/异常活动触发）
- 基于对方帖子与网站逐人撰写消息，带 12 项发送前检查清单
- review/auto 两种模式，默认发送前人工确认
- 内置 A/B 测试与每周效果报告（接受率、回复率）

## 适用场景

- 在 LinkedIn 上以安全节奏做 B2B 获客
- 把回复自动转化为约好的通话与日历邀请
- 保持公司主页每周稳定发帖并分享到群组
- 用自己 Claude Code 里的 agent 托管外联流程

## 场景标签

 · 领域:销售/营销自动化

## 证据(README 行号)

> L14: SafeReach is a Claude Code skill (an Agent Skill, `SKILL.md`). You tell your agent who you sell to, and it runs you
> L8: **Grow on LinkedIn on autopilot without getting your account banned. Your AI agent runs your outreach at a human pac

## 星数曲线

```mermaid
xychart-beta
    title "muhammad-hassan-ahmad/safereach-linkedin 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-16"]
    y-axis "stars" 8 --> 11
    line [9, 10, 10]
```

2026-12-10 9 → 2026-12-16 10（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `005c621b3df5` · [字段定义](../../DATASET.md)*
