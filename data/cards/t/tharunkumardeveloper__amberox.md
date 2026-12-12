# tharunkumardeveloper/amberox

⭐ 9 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/tharunkumardeveloper/amberox) · [官网](https://amberox.vercel.app) · 个人维护

**三 AI Agent 协作生成并代码校验活动日程、预算与清单的策划工具**

面向活动策划的 AI 应用：用户通过聊天或表单输入活动类型、日期、预算与人数，三个 Agent 分工产出日程、预算拆分与清单——Mastermind 拆解任务依赖图，Workhorse 并行起草，Devil's Advocate 用 5 个确定性代码校验器加 AI 风险审查把关，不合格发回修订（最多 2 轮）。模型用 Gemini（Flash/Flash-Lite）与 Groq，带降级链与规则式兜底；支持 SSE 流式任务图回放、压力测试、就绪评分、WhatsApp 任务分发。限定印度单日活动、卢比计价，成本为 AI 估算。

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

- 三 Agent 编排循环：拆解→并行起草→代码校验→定点修订
- 预算/时间/清单由 TypeScript 校验器决定，非模型判断，全部通过才显示 Verified
- Gemini → Groq 降级链及确定性规则式规划器兜底
- 压力测试、就绪评分、审计轨迹与 WhatsApp 任务列表

## 适用场景

- 为派对、节庆、工作坊生成可校验的日程与预算
- 用自然语言修改已有计划并自动复检超支与时间冲突
- 活动当天按实时时钟跑执行表并顺延后续安排

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L20: **The Agent Trio: AI Event Planner.** The user gives the event type, date, budget and number of guests (by chatting
> L33: 4. **Right-sized models with fallback.** Gemini 3.5 Flash thinks (Mastermind, review), Flash-Lite drafts (Workhorse

## 星数曲线

```mermaid
xychart-beta
    title "tharunkumardeveloper/amberox 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-10 9 → 2026-12-12 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `876aeacd6297` · [字段定义](../../DATASET.md)*
