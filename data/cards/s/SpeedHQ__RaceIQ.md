# SpeedHQ/RaceIQ

⭐ 59 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/SpeedHQ/RaceIQ) · [官网](https://getraceiq.com) · 个人维护

**开源模拟赛车遥测与圈速分析工具，含 AI 教练**

本地运行的模拟赛车遥测应用：从 iRacing、ACC、LMU 等游戏中捕获遥测数据，提供实时仪表盘、圈速记录（本地 SQLite 存储）、圈速对比与弯角分析、3D 回放、调校目录与社区设定范围对比。AI 教练为可选功能，通过设置面板添加 API key 直连多家提供商，也支持本地 AI。以 Windows 安装包分发，界面支持 16 种语言，无需云账号。Alpha 阶段，作者声明 AI 分析精度仍在调整。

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

- 实时遥测仪表盘：速度、输入、轮胎、悬挂、G 力、ERS/DRS 与 3D 车辆可视化
- 圈速对比与弯角检测、遥测轨迹、sector 地图分析
- 可选 AI 教练与对话，支持多提供商及本地 AI 运行
- 支持 MoTeC 日志导入与 OBS/Streamlabs 直播浏览器源挂件

## 适用场景

- 回放圈速找出 3 号弯损失时间的原因
- 对比两圈遥测与最快 sector 定位差距
- 浏览社区快调校并对比设定范围
- 直播时叠加输入与计时挂件

## 场景标签

`数据分析` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L20: It captures telemetry from your racing games, provides a live dashboard, records every lap to a local database, and
> L111: AI analysis is optional. Add your API key in the RaceIQ settings panel — multiple providers are supported. Analysi

## 星数曲线

```mermaid
xychart-beta
    title "SpeedHQ/RaceIQ 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-22"]
    y-axis "stars" 48 --> 60
    line [49, 51, 52, 54, 55, 56, 55, 56, 59, 59]
```

2026-11-23 49 → 2026-12-22 59（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b810d23c045d` · [字段定义](../../DATASET.md)*
