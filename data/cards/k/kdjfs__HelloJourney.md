# kdjfs/HelloJourney

⭐ 41 · Java · GPL-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/kdjfs/HelloJourney) · 个人维护 · 中文 README

**面向旅行者的 AI 行程规划全栈平台**

由 React Web 前端、Spring Boot 后端与 UniApp/微信小程序客户端组成的旅行规划工作区：用户输入目的地、预算与偏好，经 agentic 流水线（原生工具调用、结构化 JSON 输出、拦截无效方案的 Review Agent）生成可编辑行程；行程 enriched 地图、天气、POI、路线规划数据，支持多供应商 LLM、追问聊天、WebSocket 异步进度、知识图谱视图与 PNG 导出。运行需自备模型与地图 API 凭据，项目处于活跃开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agentic 流水线：工具调用、结构化 JSON 输出、Review Agent 拦截无效方案
- 腾讯地图/高德/Google Maps 等真实集成与自动供应商回退
- 可编辑行程工作区：撤销/重做、跨天移动、AI 局部重排变更集
- React / UniApp / 微信小程序多客户端交付与 zh/en/ja 国际化

## 适用场景

- 输入目的地、预算和偏好生成可执行的行程计划
- 在地图上查看带编号标记的交互式行程路线
- 通过知识图谱视图探索目的地及其关联
- 接受或拒绝 AI 提出的局部重排修改

## 场景标签

 · 领域:旅游/生活工具

## 证据(README 行号)

> L5: > A full-stack AI travel planning workspace for turning a destination, budget, and preferences into an actionable it
> L13: - **AI itinerary planning** with multi-provider LLM support and context-aware follow-up chat.
> L14: - **Agentic pipeline**: native tool calling, structured JSON output, and a Review Agent that blocks invalid plans.

## 星数曲线

```mermaid
xychart-beta
    title "kdjfs/HelloJourney 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-25"]
    y-axis "stars" 25 --> 42
    line [26, 41, 41]
```

2026-11-28 26 → 2026-12-25 41（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6c5f5ebf8c58` · [字段定义](../../DATASET.md)*
