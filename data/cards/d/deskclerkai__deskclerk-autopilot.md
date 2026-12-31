# deskclerkai/deskclerk-autopilot

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/deskclerkai/deskclerk-autopilot) · [官网](https://deskclerkai.com) · 组织维护 · 中文 README

**自托管 WhatsApp CRM 与共享收件箱，AI 客服支持**

自托管的开源 WhatsApp CRM、共享收件箱与 AI 客服台，基于官方 WhatsApp Cloud API 构建。将公司 WhatsApp 号码转为可管理的客户运营渠道：每条会话有归属人、每个客户有档案、群发带同意检查；AI 基于知识库回答常见问题并附引用与置信度，风险话题转人工。Python 与原生 JavaScript 编写，数据存 SQLite，以单 Docker 容器或小型服务器进程运行。单租户设计，不含积分账本或外勤调度功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 共享收件箱：会话分配、归属人制度、仅归属人可回复的严格模式
- AI 基于知识库作答，带来源引用、置信度评分与硬性话题拦截
- 公共池认领规则、保护期、每日配额与生命周期分段
- 12 个分析看板，按归属人/团队/号码/国家/标签/阶段/活动统计

## 适用场景

- B2B 外贸团队共享公司号码管理展会与网站线索的长期跟进
- B2C/DTC 品牌用 WhatsApp 处理售前、订单与复购问题
- 私域运营团队做会员续费提醒与生命周期分段触达
- 售后团队让 AI 回答故障排查与备件问题，投诉转人工

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L33: **DeskClerk AI Autopilot is a self-hosted, open-source WhatsApp CRM and shared inbox for teams.** It turns a compan
> L93: |AI that cannot be trusted|A chatbot invents prices, promises delivery dates or answers without evidence|Knowledge-

## 星数曲线

```mermaid
xychart-beta
    title "deskclerkai/deskclerk-autopilot 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5 --> 18
    line [6, 8, 9, 10, 11, 12, 13, 14, 15, 17, 17]
```

2026-12-03 6 → 2026-12-31 17（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0a10e3504787` · [字段定义](../../DATASET.md)*
