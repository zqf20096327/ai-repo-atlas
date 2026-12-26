# JS-banana/deals

⭐ 4 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/JS-banana/deals) · [官网](https://deals.laifuyou.com) · 个人维护 · 中文 README

**中英双语软件优惠目录：比价格、优惠码与截止日期**

数字产品与服务的优惠聚合目录，收录软件、云额度、课程、电子书与创意资产的价格、续费条款、优惠码与截止日期。提供搜索与筛选（类别、促销状态、终身授权、老客资格）、多优惠并排比价、本地书签与社区反馈投票，支持中英双语、明暗主题与 RSS。自动化流水线负责收集优惠、AI 抽取与核验、翻译和 logo 同步；本地运行需 Node.js 22.18+、pnpm 与 Docker Compose，内置示例数据。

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

- 价格保留商户原币种与计费周期，一键复制优惠码
- 选择 2-3 条优惠并排比较续费与条款，部分提供价格历史
- 无需注册的本地书签与「优惠是否有效」社区投票
- worker 自动执行优惠收集、AI 抽取核验与翻译

## 适用场景

- 黑五网一期间比较软件优惠的真实价格与续费成本
- 查找终身授权（lifetime）类优惠与优惠码
- 订阅 RSS 跟踪每日更新的优惠信息

## 场景标签

 · 领域:消费决策/优惠信息聚合

## 证据(README 行号)

> L21: Use Node.js 22.18 or later, pnpm 12.21.0, and Docker with Compose. From the root of a fresh clone, run these comman
> L39: |apps/worker|Automated deal collection, AI extraction and verification, translation, and logo sync|

## 星数曲线

```mermaid
xychart-beta
    title "JS-banana/deals 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1427c7bc5bf7` · [字段定义](../../DATASET.md)*
