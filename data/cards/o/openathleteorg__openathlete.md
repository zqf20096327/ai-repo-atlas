# openathleteorg/openathlete

⭐ 213 · TypeScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/openathleteorg/openathlete) · [官网](https://openathlete.org) · 个人维护

**可自托管的开源耐力训练平台：计划、同步手表、分析训练数据**

面向跑者、铁三运动员、骑行者及教练的训练平台，覆盖赛季计划、结构化训练下发到 Garmin/COROS/Suunto 手表、多来源活动导入与强度指标（CTL/ATL/TSB）、教练多学员管理。支持 Docker 一键自托管，代码 AGPL-3.0，数据可随时导出。AI 功能为可选：从一句话生成/编辑训练课、对活动生成解读，需用户自带各厂商 API key，另提供 MCP server 供外部 AI 客户端读写日历。免费版含 5 名学员，教练功能按订阅分级。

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

- 结构化训练同步至 Garmin、COROS、Suunto 手表
- 导入 Garmin/COROS/Suunto/Polar/Strava 及 FIT/GPX/TCX 文件
- 自带 key 的可选 AI 功能与 MCP server 接入 Claude/ChatGPT/Cursor
- Docker 脚本自托管，支持域名 HTTPS 自动证书

## 适用场景

- 自托管管理我的跑步/骑行训练计划与手表课表同步
- 作为教练在一屏管理多名学员的训练执行与身体状态
- 把分散在各手表平台的活动汇总做长期体能趋势分析
- 通过 MCP 让 AI 助手直接读写我的训练日历

## 场景标签

 · 领域:运动健康/训练管理

## 证据(README 行号)

> L7:  The open-source training platform for runners, trail runners, triathletes, cyclists and their coaches.
> L64: **AI, on your terms.** Generate or edit a session from a sentence, get a short read of each activity and three ques
> L40: Training platforms keep years of your data, charge coaches per athlete, and can be bought or shut down. Today's Pla

## 星数曲线

```mermaid
xychart-beta
    title "openathleteorg/openathlete 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 152 --> 218
    line [157, 161, 162, 163, 164, 165, 167, 174, 177, 178, 180, 181, 189, 192, 193, 194, 195, 197, 198, 201, 203, 206, 211, 213]
```

2026-12-02 157 → 2026-12-31 213（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `6f5d0e0d8f96` · [字段定义](../../DATASET.md)*
