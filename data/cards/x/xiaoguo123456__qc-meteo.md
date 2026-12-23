# xiaoguo123456/qc-meteo

⭐ 235 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/xiaoguo123456/qc-meteo) · [官网](https://meteo.weishenai.cn/weather-api/) · 个人维护 · 中文 README

**面向开发者与 AI Agent 的免费中国天气/数值预报 API 平台**

晴川观象是一个免费气象数据平台（免信用卡、免企业审核，个人 Token 调用），提供四类数据通道：REST API、零依赖 Python CLI（qc-meteo）、标准 SKILL.md、Remote MCP Server（Streamable HTTP，7 个内置 Tool）。数据覆盖全国 3,577 个省/市/区县城市天气与实时预警（每 5 分钟同步中央气象台）、ECMWF IFS/AIFS、GFS、GRAPES 四个数值预报模型对比、51 成员集合预报与 1940 年至今的 ERA5 历史再分析。需注册邮箱领取 Token；MIT 许可。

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

- 内置 3,577 城离线地理库，支持简称/拼音/adcode/同名消歧
- 中央气象台 1,100+ 条省市县三级实时预警，5 分钟同步
- ECMWF/GFS/GRAPES 等 4 个 NWP 模型逐时对比，最长 14–16 天
- 零依赖 CLI 与 Remote MCP Server（7 个 Tool）双接入方式

## 适用场景

- 查询中国城市实况、预报与生效预警
- 为 AI 助手/Claude Code 接入气象查询工具
- 对比多模型数值预报用于新能源功率预测场景
- 获取 1940 年以来的 ERA5 历史气象数据

## 场景标签

 · 领域:气象数据服务

## 证据(README 行号)

> L12: 晴川观象 · 免费城市天气、全国实时预警与数值天气预报 API
> L14: **晴川观象（meteo.weishenai.cn）** 是一套面向开发者、AI Agent 与气象/新能源场景的**免费开放气象平台**（免信用卡、免企业审核），一套个人 Token 同时打通 **REST API**、**零依
> L21: - **AI 原生接入（CLI + `SKILL.md` + Remote MCP）**：适配 Claude Code、Cursor、Antigravity、OpenClaw、Windsurf、Cline、Cherry Studi

## 星数曲线

```mermaid
xychart-beta
    title "xiaoguo123456/qc-meteo 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 153 --> 242
    line [160, 174, 190, 218, 235]
```

2026-12-19 160 → 2026-12-23 235（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a02db75668a7` · [字段定义](../../DATASET.md)*
