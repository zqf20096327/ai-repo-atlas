# xiaoguo123456/qc-meteo

⭐ 296 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/xiaoguo123456/qc-meteo) · [官网](https://meteo.weishenai.cn/weather-api/) · 组织维护 · 中文 README

**面向开发者与 AI Agent 的免费中国气象/能源数据 API 平台**

晴川观象是免费开放的气象与能源数据平台，提供 REST API、OpenAPI 3.1 规范、零依赖 Python CLI（qc-meteo）、SKILL.md 与 Remote MCP Server（9 个只读工具）五种接入方式。数据覆盖全国 3,577 省市区县天气、中央气象台每 5 分钟同步的实时预警、ECMWF/GFS/GRAPES 四大数值预报模型对比、51 成员集合预报、1940 年至今 ERA5 历史再分析，以及 29 省电力现货电价与 17,842 场站风光功率预测。注册邮箱即发放个人 Token，免企业审核。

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

- 全国 3,577 省市区县离线地理库，支持简称/拼音/adcode 与同名消歧
- 中央气象台实时预警（每 5 分钟同步，支持等级与灾种过滤）
- ECMWF IFS/AIFS、NOAA GFS、CMA GRAPES 四大模型对比与 51 成员集合预报
- 零依赖 CLI、SKILL.md 与 Streamable HTTP Remote MCP Server 三种 AI 接入

## 适用场景

- 查询中国城市实时天气、逐时预报与生效预警
- 对比多个数值预报模型的风速/辐射要素输出
- 导出多年 ERA5 历史气象数据为 CSV
- 为新能源功率预测获取场站与电价数据

## 场景标签

 · 领域:气象数据/API 服务

## 证据(README 行号)

> L14: **晴川观象（meteo.weishenai.cn）** 是一套面向开发者、AI Agent 与气象/新能源场景的**免费开放气象与能源数据平台**（免信用卡、免企业审核），一套个人 Token 同时打通 **REST API**
> L22: - **AI 原生接入（CLI + `SKILL.md` + Remote MCP）**：适配 Claude Code、Cursor、Antigravity、OpenClaw、Windsurf、Cline、Cherry Studi
> L105: 内置 9 个只读 MCP Tools：`search_china_cities`、`get_city_weather`、`get_weather_warnings`、`get_weather_forecast`、`compare

## 星数曲线

```mermaid
xychart-beta
    title "xiaoguo123456/qc-meteo 星数(近 8 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 147 --> 309
    line [160, 174, 190, 218, 235, 267, 279, 296]
```

2026-12-19 160 → 2026-12-26 296（+136）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `ce93c6ce67f1` · [字段定义](../../DATASET.md)*
