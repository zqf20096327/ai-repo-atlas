# MissiaL/travel-search-ru

⭐ 25 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/MissiaL/travel-search-ru) · [官网](https://agentskills.io) · 个人维护

**面向 AI agent 的俄语旅行搜索技能：机票/跟团/酒店/导览**

一个供 AI agent 调用的旅行搜索技能（Agent Skill 或远程 MCP 服务器两种接入方式），聚合 Aviasales、Travelata、Level.Travel、Tutu.ru、Tripster、Sputnik8 与 Trip.com 酒店链接，返回价格、关键参数与结果短链接。提供 search-tours、search-flights、search-trains 等 9 个 CLI 命令，仅依赖 Python 3.8+ 标准库；数据经唯一远程只读端点获取，不执行预订或长期存储。目录与示例面向俄语，但支持非俄语请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent Skill 与远程 MCP 服务器（Streamable HTTP、只读、无鉴权）两种接入方式
- 9 个 CLI 命令覆盖跟团游、机票价格日历、火车、酒店、导览活动搜索
- 仅依赖 Python 3.8+ 标准库，无 pip 包
- 面向俄语目录与请求，回复语言可跟随用户

## 适用场景

- 让 AI agent 在行程规划中检索实时机票、跟团游与导览价格
- 为俄语目的地目录生成带预订链接的行程建议
- 通过 MCP 端点为无 Agent Skills 支持的 agent 提供旅行搜索工具

## 场景标签

 · 领域:旅游/出行

## 证据(README 行号)

> L8: Поисковый слой для планирования путешествий с популярными туристическими сервисами: **Aviasales**, **Travelata**, **
> L10: Агент может составить маршрут своими обычными инструментами, а навык найдёт для него авиабилеты, поезда, пакетные т

## 星数曲线

```mermaid
xychart-beta
    title "MissiaL/travel-search-ru 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-21", "2026-12-24"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-25 23 → 2026-12-24 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bab908b48ffa` · [字段定义](../../DATASET.md)*
