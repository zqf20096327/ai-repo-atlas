# openathleteorg/openathlete

⭐ 192 · TypeScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/openathleteorg/openathlete) · [官网](https://openathlete.org) · 个人维护

**开源自托管耐力训练平台，跑者与教练的替代方案**

面向跑者、铁三运动员、骑行者及其教练的耐力训练平台，AGPL-3.0 开源、可自托管。功能覆盖按赛季规划训练日历、向 Garmin/COROS/Suunto 手表下发结构化训练、读取多品牌活动与 FIT/GPX/TCX 文件做区间与体能分析（CTL/ATL/TSB）、教练多学员仪表盘。AI 部分基于自带密钥（BYOK）或 Supporter 额度：从一句话生成/编辑训练课、生成活动解读，并提供 MCP server 供 Claude 等客户端读写训练计划。教练高级功能按月订阅收费，自托管免费无限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化训练下发至 Garmin、COROS、Suunto 手表
- BYOK 接入 OpenAI/Anthropic/Google/Mistral 等多家模型，可按功能选模型
- 内置 MCP server，支持 Claude/ChatGPT/Cursor 读取训练并写入计划
- 支持导入 Garmin、COROS、Suunto、Polar、Strava 及 FIT/GPX/TCX 文件

## 适用场景

- 自托管管理自己的多年训练数据并随时导出
- 把赛季训练计划自动同步到运动手表
- 教练在同一仪表盘管理多名学员并发消息
- 用自然语言生成训练课并写入日历

## 场景标签

 · 领域:运动训练/健康量化

## 证据(README 行号)

> L7:  The open-source training platform for runners, trail runners, triathletes, cyclists and their coaches.
> L58: **AI, on your terms.** Generate or edit a session from a sentence, get a short read of each activity and three ques
> L66: |Open source, self-hostable|✅ AGPL-3.0|❌|❌|❌|

## 星数曲线

```mermaid
xychart-beta
    title "openathleteorg/openathlete 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 137 --> 193
    line [141, 142, 144, 145, 146, 147, 149, 152, 153, 157, 161, 162, 163, 164, 165, 167, 174, 177, 178, 180, 181, 189]
```

2026-11-17 141 → 2026-12-16 189（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `2697ab82db7a` · [字段定义](../../DATASET.md)*
