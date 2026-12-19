# dropps07/forkcast

⭐ 79 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/dropps07/forkcast) · [官网](https://forkcast-frontend.onrender.com) · 个人维护

**用 AI 生成个性化多日膳食计划并生成购物清单的应用**

面向普通用户的膳食计划 Web 应用：按饮食偏好、预算与烹饪时间生成多日计划，每餐链接到真实菜谱网站的完整菜谱；支持食材库存追踪，可将计划转为一键跳转 Blinkit/BigBasket/Instamart 搜索链接的购物清单。AI 链路以 Gemini 为主、Groq 自动回退，生成结果经 Zod 校验，另提供 Tavily 网络搜索模式；内置 Demo Mode 无需 AI key 即可使用。前端 React+Vite，后端 Express，通过 SSE 流式输出计划，含限速与部署蓝图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双生成模式：纯模型生成与 Tavily 实时网络搜索菜谱
- SSE 流式输出，计划逐日生成
- 库存（pantry）追踪，规划器绕开已有食材
- Zod 校验 AI 响应与 SSRF 安全的图片代理

## 适用场景

- 按饮食偏好和预算生成一周膳食计划
- 根据家里已有食材规划每餐
- 把计划一键变成电商平台购物清单

## 场景标签

 · 领域:生活/食品工具

## 证据(README 行号)

> L8: No account needed. Open the demo, answer a few questions about diet, budget and time, and get a full multi-day plan 
> L14: - **Two generation modes** — AI Generated (pure model output) and Web Search (recipes found on the live web via Tav
> L23: The AI chain is Gemini first, Groq second. The default model is `gemini-3.5-flash-lite`, which is roughly 95 percen

## 星数曲线

```mermaid
xychart-beta
    title "dropps07/forkcast 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1 --> 86
    line [8, 45, 47, 49, 57, 66, 71, 73, 75, 76, 77, 79, 78, 79, 78, 79, 79]
```

2026-11-20 8 → 2026-12-19 79（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e15e06fa9e4c` · [字段定义](../../DATASET.md)*
