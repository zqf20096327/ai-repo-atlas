# xiaoguo123456/qc-meteo

⭐ 218 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/xiaoguo123456/qc-meteo) · [官网](https://meteo.weishenai.cn/weather-api/) · 组织维护 · 中文 README

**面向开发者与 AI Agent 的免费中国气象数据 API 与 MCP 服务**

晴川观象（meteo.weishenai.cn）提供的免费开放气象平台，以同一 Token 提供 REST API、零依赖 Python CLI（qc-meteo）、Agent SKILL.md 与 Remote MCP Server（7 个内置 Tool）。覆盖全国 3,577 省市区县城市天气与实时预警（每 5 分钟同步中央气象台）、ECMWF IFS/AIFS、NOAA GFS、CMA GRAPES 四个数值预报模型对比、ECMWF 51 成员集合预报与 1940 年至今 ERA5 历史再分析。使用需邮箱注册领取 API Token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3,577 个中国省市区县离线地理库，支持简称/拼音/adcode 与同名消歧
- 全国 1,100+ 条三级实时气象灾害预警，每 5 分钟同步
- ECMWF/GFS/GRAPES 等 4 个数值预报模型同台对比与 51 成员集合预报
- Remote MCP Server 提供 7 个面向 LLM 的气象 Tool

## 适用场景

- 查询中国任意城市的实况天气与生效预警
- 获取风速、太阳辐射等要素做新能源功率预测
- 在 Claude Code、Cursor 等 Agent 中接入气象查询能力
- 读取 ERA5 逐小时历史气象数据做分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: **晴川观象（meteo.weishenai.cn）** 是一套面向开发者、AI Agent 与气象/新能源场景的**免费开放气象平台**，一套 Token 同时提供 **REST API**、**零依赖命令行 CLI（`qc-m
> L18: - **AI 原生接入（CLI + `SKILL.md` + Remote MCP）**：适配 Claude Code、Cursor、Antigravity、OpenClaw、Windsurf、Cline、Dify、Coze。
> L82: |`POST /api/mcp`|Token|Streamable HTTP Remote MCP Server（7 个面向 LLM 优化的气象工具）|

## 星数曲线

```mermaid
xychart-beta
    title "xiaoguo123456/qc-meteo 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 155 --> 223
    line [160, 174, 190, 218]
```

2026-12-19 160 → 2026-12-22 218（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `81bea06a366f` · [字段定义](../../DATASET.md)*
