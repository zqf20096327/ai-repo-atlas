# Han-1413141/dsh-cost-meter

⭐ 854 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Han-1413141/dsh-cost-meter) · 个人维护 · 中文 README

**DeepSeek Harness 的成本/令牌用量与订阅额度追踪插件**

面向 DeepSeek Harness（DSH）宿主的插件：按会话、模型和调用追踪成本与令牌用量，聚合账户余额、订阅额度与预算，区分 API 计费与 Plan 等价值，支持多供应商费率、峰谷计费提醒、统计图表与数据导出。提供中英文双语界面、侧边栏与输入框可配置显示，桌面与 Web 两种安装路径，要求 Node.js ≥ 20 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按会话/模型/调用粒度的成本与令牌统计，含 parent/subagent 成本归属
- 聚合 Codex/ChatGPT、Claude、GLM、Kimi、通义等订阅额度与自定义余额源
- 峰谷计费时段倒计时与弹出/系统通知提醒
- 支持历史导入、留存与存储控制，可导出会话数据

## 适用场景

- 追踪我在 DeepSeek API 上的会话开销与缓存命中率
- 把各家订阅计划的额度集中在一张卡片里查看
- 设置日/月预算并在峰谷计费切换前收到提醒

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  Cost tracking and subscription quotas for DeepSeek Harness
> L14: Track costs and tokens by conversation, model and call. View account balances, subscription quotas and budgets toge

## 星数曲线

```mermaid
xychart-beta
    title "Han-1413141/dsh-cost-meter 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 703 --> 864
    line [716, 720, 728, 737, 741, 746, 751, 757, 764, 771, 774, 786, 791, 794, 799, 801, 804, 811, 815, 822, 825, 851, 851]
```

2026-11-18 716 → 2026-12-17 851（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d6364d5a2a82` · [字段定义](../../DATASET.md)*
