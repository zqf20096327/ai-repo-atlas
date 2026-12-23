# dshworks/awesome-dsh-plugins

⭐ 39 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/dshworks/awesome-dsh-plugins) · [官网](https://dsh.works/awesome-dsh-plugins/) · 组织维护 · 中文 README

**给 dsh 用户的开源插件注册表：经人工过滤的 4.8 万条插件数据**

DeepSeek Harness（dsh）生态的插件、bundle 与技能开放数据注册表，收录 48,781 条来自 29,256 位作者的条目，按 17 个功能领域组织。以 data/plugins.json 为唯一数据源，README 由数据渲染生成，提供 JSON 与统计接口供程序化消费。每条记录携带安装路径证据（path#key）、验证的 dsh 版本与日期，拒绝条目连同理由公开发布；另有经 npm 名称双向核验的插件市场索引，可在 dsh 0.2.1+ 的 Discover 标签页浏览安装。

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

- 以 JSON 为源的数据型清单：plugins.json/stats.json 可直接被程序消费
- 每条目强制携带 evidence 路径与 verifiedAgainst 版本，validate 脚本拒绝无法引证的状态
- npm 名称经 registry.url 双向所有权核验，失效名称入库并停止展示
- publishes market/index.json，可加入 dsh 0.2.1+ 的自定义插件市场

## 适用场景

- 在 dsh 的 Discover 标签页浏览并安装经过验证的插件
- 为插件生态分析直接读取 JSON 数据做统计或构建工具
- 查询某个插件在哪个 dsh 版本上被验证过

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: A spam-filtered, open-data registry of DeepSeek Harness (`dsh`) plugins, bundles, and skills — 48,781 entries from 2
> L11: Most awesome lists are prose. This one is data: `data/plugins.json` is the source of truth, this README is rendered
> L37: How much filtering that is, measured on 2026-12-22: **49,064** repositories carry a dsh discovery topic and **47,63

## 星数曲线

```mermaid
xychart-beta
    title "dshworks/awesome-dsh-plugins 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-10", "2026-12-13", "2026-12-23"]
    y-axis "stars" 35 --> 40
    line [36, 37, 38, 39, 39]
```

2026-11-24 36 → 2026-12-23 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0d1262d95609` · [字段定义](../../DATASET.md)*
