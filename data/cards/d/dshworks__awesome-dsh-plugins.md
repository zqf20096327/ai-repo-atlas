# dshworks/awesome-dsh-plugins

⭐ 39 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/dshworks/awesome-dsh-plugins) · [官网](https://dsh.works/awesome-dsh-plugins/) · 组织维护 · 中文 README

**给 dsh 用户的 spam 过滤插件开源数据注册表**

以数据为核心的 DeepSeek Harness（dsh）插件注册表：源文件为 data/plugins.json，README 由其渲染，收录 48,781 条条目（来自 29,256 作者、17 个功能领域）。每条记录携带证据路径（path#key）与验证版本/日期字段，scripts/validate.mjs 拒绝无法引用证据的条目；对 npm 名称做双向所有权核对，被拒与停用条目连同原因发布在 rejected.json/unpublished.json。可通过 dsh 0.2.1+ 的 Discover 标签页添加其 market index 安装插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48,781 条插件/包/技能条目，以 plugins.json 为数据源
- 每条带 verifiedAgainst/lastVerified 与 evidence 证据路径字段
- npm 名称经所有权双向核对，停用/拒绝条目公开原因
- 可作为 dsh 0.2.1+ Discover 标签页的自定义市场索引

## 适用场景

- 浏览和筛选 dsh 生态的插件、bundle 与技能
- 在 dsh 的 Discover 标签页添加此索引安装插件
- 以 JSON 数据为基础构建自己的插件目录或分析
- 查询某插件验证过的 dsh 版本与证据文件

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: A spam-filtered, open-data registry of DeepSeek Harness (`dsh`) plugins, bundles, and skills — 48,781 entries from 2
> L11: Most awesome lists are prose. This one is data: `data/plugins.json` is the source of truth, this README is rendered
> L20: ## Use this registry in dsh's Discover tab

## 星数曲线

```mermaid
xychart-beta
    title "dshworks/awesome-dsh-plugins 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-10", "2026-12-13", "2026-12-22"]
    y-axis "stars" 35 --> 40
    line [36, 37, 38, 39, 39]
```

2026-11-23 36 → 2026-12-22 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `93bd2dfe98e6` · [字段定义](../../DATASET.md)*
