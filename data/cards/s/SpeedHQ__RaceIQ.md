# SpeedHQ/RaceIQ

⭐ 56 · TypeScript · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/SpeedHQ/RaceIQ) · [官网](https://getraceiq.com) · 个人维护

**模拟赛车遥测与圈速分析桌面应用，附AI驾驶教练**

运行于 Windows 的模拟赛车伴生应用：从赛车游戏捕获 UDP/共享内存遥测数据，提供实时仪表盘、逐圈记录到本地 SQLite 数据库、圈速对比与弯角分析、3D 可视化、车辆调校目录与直播推流组件。可选 AI 教练功能分析驾驶技术与调校，需自行填入 API key，数据直连供应商 API；亦支持本地 AI 运行。全部数据留在本机，无需云端账户。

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

- 实时遥测仪表盘：速度、输入、轮胎、悬挂、G力、ERS/DRS 与 3D 车辆可视化
- 圈速记录、对比与弯角检测分析，数据存于本地 SQLite
- 可选 AI 教练：驾驶技巧与调校反馈，支持多供应商 API key 或本地 AI
- 支持 MoTeC 日志导入与 OBS/Streamlabs 直播组件

## 适用场景

- 对比两圈遥测找出过弯损失的时间
- 浏览社区调校数据选择车辆设置
- 为直播叠加实时驾驶数据组件
- 用 AI 教练获得长期驾驶改进建议

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L22: It captures telemetry from your racing games, provides a live dashboard, records every lap to a local database, and
> L32: - **AI coaching and chats** — get feedback on driving technique, setups, tires, and long-term improvement, with sav
> L113: AI analysis is optional. Add your API key in the RaceIQ settings panel — multiple providers are supported. Analysi

## 星数曲线

```mermaid
xychart-beta
    title "SpeedHQ/RaceIQ 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 45 --> 57
    line [46, 47, 49, 51, 52, 54, 55, 56, 55, 56, 56]
```

2026-11-18 46 → 2026-12-17 56（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8bd3e5a7e687` · [字段定义](../../DATASET.md)*
