# calderbuild/MeetSpot

⭐ 541 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/calderbuild/MeetSpot) · [官网](https://meetspot-irq2.onrender.com/) · 个人维护 · 中文 README

**为多人聚会计算公平汇合点并推荐地点的 AI Agent**

MeetSpot 计算所有参与者的地理公平中心，再结合 POI 搜索与多因素打分推荐场所。内部为 ReAct Agent（基于 DeepSeek），按请求复杂度自动在规则模式与 LLM 模式间切换，最终得分为规则分与 LLM 分加权混合，并输出推理过程可视化；接入 Qloo 做群体口味排序（每人单独打分取 maximin），在国际路径上可调用 Google Routes 校验真实通勤时间上限。部署形态包括 FastAPI Web 服务、Docker 与 Electron macOS 桌面版（内置 RevenueCat 免费额度与 Pro 解锁）。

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

- ReAct Agent 按复杂度评分自动选择规则模式或 LLM 模式，超时回退规则模式
- 接入 Qloo 按每人口味单独打分，以 least-satisfied（maximin）策略排序场所
- 调用 Google Routes computeRouteMatrix 校验每人真实通勤时间是否超限
- Electron macOS 桌面版，服务端校验 RevenueCat entitlement

## 适用场景

- 多人（如同学、同事）约定见面时寻找对大家通勤都公平的地点
- 按小组各自喜好推荐餐厅/咖啡馆并解释每人匹配原因
- 自部署 API 服务，为应用提供会面点推荐接口

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L5: ### AI Agent for Multi-Person Meeting Point Recommendations
> L26: Most location tools return results near *you*. MeetSpot calculates the **geographic center** of all participants an
> L78: MeetSpot is an **AI Agent** - it makes autonomous decisions based on request complexity, not just executes searches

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b88c8eab0d55` · [字段定义](../../DATASET.md)*
