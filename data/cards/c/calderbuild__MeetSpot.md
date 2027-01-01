# calderbuild/MeetSpot

⭐ 541 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/calderbuild/MeetSpot) · [官网](https://meetspot-irq2.onrender.com/) · 个人维护 · 中文 README

**为多人聚会计算公平会面点并推荐场所的 AI Agent**

为多人出行场景计算各参与者地址的地理中心，结合 LLM 解析约束与多因素评分推荐餐厅、咖啡馆等场所。按请求复杂度自动选择规则模式或 Agent 模式（LLM 推理失败时回退规则模式）。国际路径可调用 Google Routes 核查每人真实通勤时间，中国路径用高德；Qloo 集成按每人口味做 maximin 排名。提供 Web API、macOS Electron 桌面版与 Docker 部署；免费额度每日 1 次，自托管可用 FREE_DAILY_LIMIT=0 关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按请求复杂度自动切换规则模式与 Agent 模式（ReAct agent over DeepSeek）
- Google Routes computeRouteMatrix 核查每人真实通勤时间并解释候选取舍
- Qloo 按人评分的 maximin 口味公平排名与口味热力图
- 5 步流水线：地理编码→中心计算→POI 搜索→排名→交互式地图生成

## 适用场景

- 多人聚会时找对大家都相对通勤公平的地点
- 按小组各成员口味筛选候选餐厅并给出解释
- 自托管部署为内部使用的地点推荐 API

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L5: ### AI Agent for Multi-Person Meeting Point Recommendations
> L78: MeetSpot is an **AI Agent** - it makes autonomous decisions based on request complexity, not just executes searches
> L106: Final Score = Rule Score × 0.4 + LLM Score × 0.6

## 星数曲线

```mermaid
xychart-beta
    title "calderbuild/MeetSpot 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 540 --> 543
    line [542, 541, 542, 541, 541]
```

2026-12-16 542 → 2027-01-01 541（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5619f678ebdc` · [字段定义](../../DATASET.md)*
