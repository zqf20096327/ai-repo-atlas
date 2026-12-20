# dshworks/awesome-dsh-plugins

⭐ 39 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/dshworks/awesome-dsh-plugins) · [官网](https://dsh.works/awesome-dsh-plugins/) · 组织维护 · 中文 README

**面向 dsh 用户的插件/技能开放数据注册表，过滤生态垃圾**

以 JSON 数据为核心的 DeepSeek Harness（dsh）插件注册表：收录 44,890 条来自 27,042 位作者的条目，覆盖 17 个功能领域，每条记录安装路径证据（path#key）与验证时的 dsh 版本和日期。条目经人工开仓审查与拒绝机制过滤，拒绝记录连同理由公开在 rejected.json。数据可经 curl 直接获取，也可在 dsh 0.2.1+ 的 Discover 标签页作为自定义插件市场索引浏览与安装；附精选清单与按功能领域分组的表格。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- data/plugins.json 为唯一事实源，README 由其渲染生成
- 每条记录 verifiedAgainst/lastVerified/evidence 三字段防兼容声明过期
- 拒绝仓库连同理由与复检日期公开发布（rejected.json）
- npm 字段经双向所有权核验，失效名称停入 unpublished.json

## 适用场景

- 在 dsh 的 Discover 标签页浏览并安装经过验证的插件
- 基于 plugins.json 直接构建自己的插件检索或统计工具
- 查找 dsh 生态中经人工核实的精选插件

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: A spam-filtered, open-data registry of DeepSeek Harness (`dsh`) plugins, bundles, and skills — 44,890 entries from 2
> L11: Most awesome lists are prose. This one is data: `data/plugins.json` is the source of truth, this README is rendered
> L20: ## Use this registry in dsh's Discover tab

## 星数曲线

```mermaid
xychart-beta
    title "dshworks/awesome-dsh-plugins 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-10", "2026-12-13", "2026-12-20"]
    y-axis "stars" 34 --> 40
    line [35, 36, 37, 38, 39, 39]
```

2026-11-21 35 → 2026-12-20 39（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `aa3a97a3550b` · [字段定义](../../DATASET.md)*
