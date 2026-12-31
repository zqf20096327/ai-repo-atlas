# IvanGoranov02/critics

⭐ 5 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/IvanGoranov02/critics) · [官网](https://igoranov.com) · 个人维护

**用虚构顾客在真实浏览器中测试你的产品并报告流失点**

Critics 是一种软件开发方法/技能包：派 12 种虚构顾客角色（可按产品定制）在真实浏览器中使用你的站点、应用或 demo，每个角色的耐心会因糟糕体验消耗，耗尽即离开，并报告在哪一步、为何离开、转而去了哪里。工作流程包括搜索相似产品的真实抱怨、给角色设置思维方式、修复后让同一批顾客复查。安装方式为 Claude Code 插件或复制 skills 目录。限制：由模型扮演，不构成用户研究；单个页面消耗约 11 万 token；需在测试副本上运行，非无障碍审计。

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

- 12 种虚构顾客角色在真实浏览器中操作产品，耐心耗尽即离开
- 报告包含每个顾客放弃的具体时刻、原因与替代去向
- quick/normal/full 三档测试规模，修复后同批顾客复查对比
- 自述对照测试：找错能力与普通审查者相当，差异在流失点洞察

## 适用场景

- 上线前对落地页做一次快速流失点检查
- 对预订/电商等站点跑完整顾客面板评估
- 修复后让同一批虚构顾客回访验证改进效果

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Critics is a software development method. It sends invented customers into your site, app or demo. They use it in a 
> L55: - **Not customer research.** The critics are played by a model. They find faults and irritations. They do not prove

## 星数曲线

```mermaid
xychart-beta
    title "IvanGoranov02/critics 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-27 4 → 2026-12-31 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `ab21fdcac923` · [字段定义](../../DATASET.md)*
