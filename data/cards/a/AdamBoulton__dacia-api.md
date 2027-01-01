# AdamBoulton/dacia-api

⭐ 20 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/AdamBoulton/dacia-api) · 个人维护

**给车主读取 Dacia 电动车实时数据的零依赖 Python CLI**

非官方的 My Dacia / Renault Wired (Kamereon) API 文档、端点清单与零依赖 Python CLI，读取电池电量、续航、充电状态、空调/充电计划、GPS 位置与里程等只读遥测数据。支持一次性设备信任与 JWT 缓存、原始端点 GET 访问，附带 AGENTS.md/SKILL.md 供 AI agent 使用，并提供 Home Assistant 集成。写操作（启动空调、充电）尚未验证，默认不暴露；部分端点在 GB 版 Dacia Spring 上返回 403/404。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖 Python CLI，Python 3.10+，MIT 许可
- 读取电池 SoC、续航、充电会话、HVAC、GPS、里程等只读数据
- Gigya 双因素一次性设备信任与 JWT 原子缓存（权限 0600）
- 附带 AGENTS.md 与 SKILL.md，输出结构化 --json 供 AI agent 使用

## 适用场景

- 在 Home Assistant 或平板墙显上展示实时电量与充电状态
- 用 cron/webhook 自动触发低谷充电提醒与续航检查
- 把车辆 JSON 遥测数据接入语音助手或本地 LLM
- 自建车载 App 或自定义仪表盘界面

## 场景标签

 · 领域:车联网/智能家居工具

## 证据(README 行号)

> L15: `dacia-api` unlocks the same live backend behind the **My Dacia** mobile app (`com.dacia.mydacia.one.fr`, Renault W
> L21: - **Connect AI assistants & agents:** Feed structured `--json` vehicle data into voice assistants, coding agents, o
> L101: - Write/control POST actions (`actions/hvac-start`, `kcm charge/start`, `ev/settings` writes) are **not yet verifi

## 星数曲线

```mermaid
xychart-beta
    title "AdamBoulton/dacia-api 星数(近 5 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 15 --> 21
    line [16, 17, 18, 20, 20]
```

2026-12-24 16 → 2027-01-01 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d753bdf606de` · [字段定义](../../DATASET.md)*
