# melo-foundation/ai-plan-value

⭐ 3 · JavaScript · 推送 2026-12-21 · [GitHub](https://github.com/melo-foundation/ai-plan-value) · [官网](https://melo-foundation.github.io/ai-plan-value/) · 组织维护

**按每任务真实成本对 AI 编程订阅排名的对比站点**

聚合 Artificial Analysis、CursorBench、OpenRouter 等多个数据源，将各 AI 编程订阅套餐的补贴额度与按任务的基准测试成本相除，得出每任务真实成本并排名。数据由 GitHub Actions 每 6 小时刷新并部署到 GitHub Pages；对每个数字标注可靠性等级；数据异常时自动开 GitHub issue 告警。本地运行仅需 Node.js 20+、无 npm 依赖；社区可通过 kits 在自己订阅上实测补贴并回传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每任务真实成本 = API 价格 ÷ 订阅补贴 的统一算法
- 10 余个上游数据源，每 6 小时自动刷新部署
- 按可靠性分级标注每个数字（docs/RELIABILITY.md）
- 提供测量工具包（kits）供用户实测订阅补贴

## 适用场景

- 订阅 AI 编程套餐前比较各家的每任务真实成本
- 跟踪官方定价页变动与上游数据源告警
- 为缺少数据的套餐贡献实测补贴数据

## 场景标签

 · 领域:AI 服务定价/基准数据聚合

## 证据(README 行号)

> L5: AI coding subscriptions ranked by real cost per task: the API price of the work divided by the plan's subsidy.
> L17: Refreshed every 6 hours by GitHub Actions (`.github/workflows/deploy.yml`) and deployed to GitHub Pages.
> L21: |Artificial Analysis API (free tier, `AA_API_KEY` secret)|Intelligence Index, cost per task, capability indices, to

## 星数曲线

```mermaid
xychart-beta
    title "melo-foundation/ai-plan-value 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `22c98360a445` · [字段定义](../../DATASET.md)*
