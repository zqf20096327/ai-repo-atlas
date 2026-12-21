# SpeedHQ/RaceIQ

⭐ 59 · TypeScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/SpeedHQ/RaceIQ) · [官网](https://getraceiq.com) · 个人维护

**开源模拟赛车遥测与圈速分析应用，含 AI 教练**

免费的模拟赛车遥测桌面应用：捕获 iRacing、ACC、LMU 等游戏的 UDP/共享内存遥测数据，提供实时仪表盘、逐圈本地记录（SQLite）、圈速对比、3D 回放、调校目录与直播推流组件，全部本地运行。AI 教练为可选项，需自备 API key（多提供商支持，直连无中转），也可按本地 AI 指南在本机运行。Windows 安装包分发，标注为 Alpha 软件；低优先级游戏功能迭代较慢但持续支持。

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

- 捕获多款赛车游戏遥测，实时仪表盘与 3D 可视化
- 本地 SQLite 存储全部圈速/会话数据，无云端账号
- 可选 AI 教练：多 API 提供商直连或本地 AI
- 16 种语言界面，含简体中文

## 适用场景

- 逐圈对比找出弯道损失的时间点
- 浏览社区调校目录并比较 fast tunes
- 给 OBS/Streamlabs 直播加遥测组件
- 离线管理自己的驾驶趋势与改进记录

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L20: It captures telemetry from your racing games, provides a live dashboard, records every lap to a local database, and
> L111: AI analysis is optional. Add your API key in the RaceIQ settings panel — multiple providers are supported. Analysi

## 星数曲线

```mermaid
xychart-beta
    title "SpeedHQ/RaceIQ 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 46 --> 60
    line [47, 49, 51, 52, 54, 55, 56, 55, 56, 59, 59]
```

2026-11-22 47 → 2026-12-21 59（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4a32aea92cec` · [字段定义](../../DATASET.md)*
