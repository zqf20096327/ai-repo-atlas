# dshworks/awesome-dsh-plugins

⭐ 37 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/dshworks/awesome-dsh-plugins) · [官网](https://dsh.works/awesome-dsh-plugins/) · 组织维护 · 中文 README

**经过垃圾过滤的 DeepSeek Harness 插件开源数据登记库**

以 open-data 形式维护的 dsh（DeepSeek Harness）插件、bundle 与 skill 登记库：36,924 条条目来自 22,269 名作者，覆盖 17 个功能领域。`data/plugins.json` 为唯一数据源，README 由其渲染；每条条目记录安装路径证据（path#key）与核验版本、日期（verifiedAgainst/lastVerified），无证据的条目会被 validate 脚本拒绝。筛选流程公开拒绝名单与理由，npm 名称需通过所有权双向核验，过时条目定期复检。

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

- 36,924 条条目，每条携带安装路径证据与核验版本
- 公开拒绝清单 data/rejected.json 及拒绝理由与复检日期
- npm 名称所有权双向核验，失联名称进入 parked 状态
- 条目以 JSON 发布，可直接 curl 获取全量数据或统计

## 适用场景

- 在 dsh Discover 标签页添加自定义插件市场索引
- 基于 plugins.json 构建自己的插件检索或统计工具
- 查询某个 dsh 插件上次被核验的版本与日期

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: A spam-filtered, open-data registry of DeepSeek Harness (`dsh`) plugins, bundles, and skills — 36,924 entries from 2
> L11: Most awesome lists are prose. This one is data: `data/plugins.json` is the source of truth, this README is rendered
> L22: dsh 0.2.1 and later can browse a plugin market from one JSON index at a URL you add. The feature is experimental. T

## 星数曲线

```mermaid
xychart-beta
    title "dshworks/awesome-dsh-plugins 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-22", "2026-11-25", "2026-12-08"]
    y-axis "stars" 31 --> 38
    line [32, 35, 36, 37, 37]
```

2026-11-08 32 → 2026-12-08 37（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `c6280eee11a5` · [字段定义](../../DATASET.md)*
