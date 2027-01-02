# xiaoguo123456/qc-meteo

⭐ 338 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/xiaoguo123456/qc-meteo) · [官网](https://meteo.weishenai.cn/weather-api/) · 个人维护 · 中文 README

**面向开发者与 AI Agent 的免费中国气象数据 API 平台**

晴川观象提供免费开放的气象与能源数据服务：内置 3,577 个省/市/区县离线地理库的城市天气查询、每 5 分钟同步中央气象台的三级实时灾害预警、ECMWF IFS/AIFS/GFS/GRAPES 四个数值预报模型对比、ECMWF 51 成员集合预报、1940 年至今 ERA5 历史再分析（免 CDS 排队），以及 29 省电力现货电价与 17,842 场站风光功率预测。接入方式包括 REST API、OpenAPI 3.1、零第三方依赖 CLI（qc-meteo）、SKILL.md 与 Remote MCP Server（9 个只读 Tool），需注册邮箱领取个人 Token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3,577 个中国省/市/区县地理库，支持拼音、adcode 与同名消歧
- 4 大数值预报模型（ECMWF IFS/AIFS、GFS、GRAPES）逐时对比与 51 成员集合预报
- ERA5 历史数据 1940 年至今，支持多年自动分段导出 CSV
- 同一 Token 打通 REST API、CLI、SKILL.md 与 Remote MCP（Streamable HTTP）

## 适用场景

- 给 AI Agent（Claude Code/Cursor 等）接入天气与预警查询工具
- 查询城市实时天气、预警与未来 7–14 天预报
- 新能源场景下查询电价与风光场站功率预测
- 导出 ERA5 历史气象数据做分析

## 场景标签

 · 领域:气象/数据服务

## 证据(README 行号)

> L14: **晴川观象（meteo.weishenai.cn）** 是一套面向开发者、AI Agent 与气象/新能源场景的**免费开放气象与能源数据平台**（免信用卡、免企业审核），一套个人 Token 同时打通 **REST API**
> L22: - **AI 原生接入（CLI + `SKILL.md` + Remote MCP）**：适配 Claude Code、Cursor、Antigravity、OpenClaw、Windsurf、Cline、Cherry Studi
> L105: 内置 9 个只读 MCP Tools：`search_china_cities`、`get_city_weather`、`get_weather_warnings`、`get_weather_forecast`、`compare

## 星数曲线

```mermaid
xychart-beta
    title "xiaoguo123456/qc-meteo 星数(近 14 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 144 --> 345
    line [160, 174, 190, 218, 235, 267, 279, 296, 302, 306, 320, 324, 329, 329]
```

2026-12-19 160 → 2027-01-02 329（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bff897cd16ca` · [字段定义](../../DATASET.md)*
