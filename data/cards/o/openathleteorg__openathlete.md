# openathleteorg/openathlete

⭐ 203 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/openathleteorg/openathlete) · [官网](https://openathlete.org) · 个人维护

**面向耐力运动员的自托管开源训练平台（TrainingPeaks 开源替代）**

自托管耐力训练平台，覆盖赛季规划、结构化训练课下发到手表（Garmin/COROS/Suunto）、活动分析（区间时间、爬坡检测、CTL/ATL/TSB 负荷指标）、教练看板与实时聊天。AI 为可选功能：从一句话生成或编辑训练课、生成活动解读，支持自带 API key 或本地模型，另提供 MCP server 供 Claude/ChatGPT/Cursor 读取训练数据并写入课表。AGPL-3.0，数据可随时导出；教练功能按运动员数量分档收费。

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

- 结构化训练课下发至 Garmin、COROS、Suunto 手表
-  fitness/fatigue/form（CTL/ATL/TSB）负荷公式在仓库内公开
- AI 自带 key（多供应商或本地模型），提供 MCP server 接入 Claude/ChatGPT/Cursor
- Docker 一键自托管脚本，支持域名与自动 HTTPS

## 适用场景

- 跑者/骑行者规划赛季并同步训练课到手表
- 教练在一个看板管理多名运动员并即时沟通
- 自托管并保留全部训练数据可导出
- 通过 MCP 让 AI 助手读取训练数据并安排课表

## 场景标签

 · 领域:运动健康/训练管理

## 证据(README 行号)

> L5:  Serious endurance training. Without the subscription.
> L64: **AI, on your terms.** Generate or edit a session from a sentence, get a short read of each activity and three ques
> L177: ### Self-hosting with Docker

## 星数曲线

```mermaid
xychart-beta
    title "openathleteorg/openathlete 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 141 --> 208
    line [146, 147, 149, 152, 153, 157, 161, 162, 163, 164, 165, 167, 174, 177, 178, 180, 181, 189, 192, 193, 194, 195, 197, 198, 201, 203]
```

2026-11-25 146 → 2026-12-24 203（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `edd1d0095dac` · [字段定义](../../DATASET.md)*
