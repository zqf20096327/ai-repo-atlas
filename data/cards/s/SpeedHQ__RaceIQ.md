# SpeedHQ/RaceIQ

⭐ 63 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/SpeedHQ/RaceIQ) · [官网](https://getraceiq.com) · 个人维护

**开源赛车模拟遥测分析应用：圈速对比与可选 AI 驾驶指导**

读取 iRacing、LMU、ACC 等赛车模拟游戏的遥测数据，提供实时仪表盘、圈速记录到本地数据库、圈速分析与对比、3D 回放、调校目录与社区设置范围比较，数据全部存储在本机 SQLite。AI 教练与 AI 分析为可选功能：在设置中填入 API key，直连提供商；也可参照指南配置本地 AI。Windows 安装包分发，控制台游戏需配合 Windows 主机经有线网络转发 UDP。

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

- 支持 7 款赛车游戏的遥测捕获（自动检测或 UDP 配置）
- 圈速对比、弯角检测、遥测轨迹与 3D 回放
- 可选 AI 教练：API key 直连提供商或本地 AI，不经中间服务器
- MoTeC 日志导入、OBS/Streamlabs 浏览器源 overlay、16 种界面语言

## 适用场景

- 分析自己在第 3 弯为什么比他人慢并对比圈速差异
- 浏览社区快速调校并比较设置范围
- 直播时通过 overlay 显示遥测与计时信息
- 全程本地存储、无云账号的圈速数据管理

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Free, open-source sim racing telemetry app: real-time dashboard, lap analysis and iterative experiments for car set
> L30: - **AI coaching and chats** — get feedback on driving technique, setups, tires, and long-term improvement, with sav
> L112: AI analysis is optional. Add your API key in the RaceIQ settings panel — multiple providers are supported. Analysi

## 星数曲线

```mermaid
xychart-beta
    title "SpeedHQ/RaceIQ 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 50 --> 64
    line [51, 52, 54, 55, 56, 55, 56, 59, 60, 62, 63]
```

2026-11-26 51 → 2026-12-25 63（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `11a2c8130cac` · [字段定义](../../DATASET.md)*
