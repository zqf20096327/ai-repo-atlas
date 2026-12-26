# austincosmo/open-weather-mcp

⭐ 3 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/austincosmo/open-weather-mcp) · 个人维护 · 中文 README

**为 AI agent 提供天气数据与 EPW 气象文件的 MCP 服务器**

基于 Open-Meteo 数据源（免 key）的 stdio MCP 服务器，向 agent 暴露 8 个工具：地理编码、当前天气、1–16 天预报、ERA5 历史数据、建筑能耗模拟用逐时气象序列、CMIP6 气候预估，并可生成 EnergyPlus/OpenStudio/DesignBuilder 可直接加载的 EPW（含 TMY 典型年，Sandia Finkelstein–Schafer 法）。面向建筑能耗模拟场景与一般天气查询 agent。需 Python 3.10+，默认返回紧凑聚合以省 token，导出文件默认写入 ~/weather，含数据完整性检查与中文地名搜索支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 MCP 工具：地理编码、预报、ERA5 历史、CMIP6 预估等
- 生成 EnergyPlus 可加载的 EPW 文件（实际年与 TMY 典型年两种）
- 模拟场景输出逐时干球温度、太阳辐射与度日数
- 中文地名搜索（上海/中国上海等写法）与逐时时间戳校验

## 适用场景

- 为 EnergyPlus/OpenStudio 模拟生成任意场地的气象文件
- 让 agent 查询当前天气与多日预报
- 获取历史气候数据做采暖/制冷度日分析
- 获取未来气候情景（CMIP6）数据进行建筑能耗分析

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L7: Open-source weather data MCP server for AI agents — current conditions,
> L147: ## Use with an MCP client
> L24: ## Tools

## 星数曲线

```mermaid
xychart-beta
    title "austincosmo/open-weather-mcp 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1d1167b88b70` · [字段定义](../../DATASET.md)*
