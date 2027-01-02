# SpeedHQ/RaceIQ

⭐ 68 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/SpeedHQ/RaceIQ) · [官网](https://getraceiq.com) · 个人维护

**模拟赛车遥测与圈速分析桌面应用，含可选 AI 教练**

面向模拟赛车玩家的开源遥测与圈速分析应用：实时仪表盘、OBS/桌面 overlay、自动记录每圈并支持 3D 回放、圈速对比、弯角分析与 MoTeC 日志导入，数据存于本地 SQLite，无需账号或订阅。支持 iRacing、LMU、ACC、AC Evo、AMS2、F1 25、Forza 等七款游戏，界面提供 16 种语言。AI 教练与对话为可选功能，需自行填入 API key 或按指南配置本地 AI。当前为 Alpha 阶段软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 实时遥测仪表盘与 OBS/Streamlabs 浏览器源 overlay
- 自动记录圈速，支持 3D 回放、圈速对比与弯角级分析
- 数据全部保存在本地 SQLite，无云账号依赖
- AI 教练为可选功能，支持多家 API 提供方与本地 AI

## 适用场景

- 录制并逐弯分析练习圈，找出损失时间的位置
- 两圈并排对比查看分段时间差
- 直播时在游戏画面上叠加遥测信息
- 浏览社区调校目录并比较调校数据

## 场景标签

`数据分析` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L21: - **After the session** — every lap recorded automatically, then replayed in 3D, compared side by side and broken d
> L34: - **AI coaching and chats** — get feedback on driving technique, setups, tires, and long-term improvement, with sav
> L133: AI analysis is optional. Add your API key in the RaceIQ settings panel — multiple providers are supported. Analysi

## 星数曲线

```mermaid
xychart-beta
    title "SpeedHQ/RaceIQ 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 54 --> 69
    line [55, 56, 55, 56, 59, 60, 62, 63, 66, 68, 68]
```

2026-12-04 55 → 2027-01-02 68（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `39a9d7375981` · [字段定义](../../DATASET.md)*
