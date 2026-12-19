# dshworks/awesome-dsh-plugins

⭐ 39 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/dshworks/awesome-dsh-plugins) · [官网](https://dsh.works/awesome-dsh-plugins/) · 个人维护 · 中文 README

**DeepSeek Harness 插件/技能的开源数据化注册表**

以 JSON 为事实来源的 dsh（DeepSeek Harness）插件、bundle 与技能注册表，收录 36,924 条来自 22,269 位作者的条目，按形态（plugin/skill/bundle/theme/tool）与功能标签两个维度组织。每条目记录安装路径证据（path#key）与验证版本/日期（verifiedAgainst/lastVerified），validate 脚本强制要求引用证据；npm 名称字段通过双向解析校验（package repository URL 与 repo 声明一致）。对 GitHub topic 中的仓库逐个开封审核，拒绝条目连同理由发布在 rejected.json。README 自 JSON 渲染，并发布 dsh 0.2.1+ Discover 标签页可订阅的 market index。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36,924 条经开封审核的条目，83% 覆盖率统计公开可复核
- 每条目携带安装路径证据（path#key）与验证版本/日期字段
- npm 名称双向所有权校验，失名条目停靠在 unpublished.json
- 发布可被 dsh Discover 标签页直接订阅的 market index JSON

## 适用场景

- 为 dsh 查找经过验证的插件、技能与主题
- 把 registry 作为插件市场索引接入 dsh 的 Discover 标签页
- 直接基于 plugins.json 构建自己的插件检索或分析工具

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: A spam-filtered, open-data registry of DeepSeek Harness (`dsh`) plugins, bundles, and skills — 36,924 entries from 2
> L11: Most awesome lists are prose. This one is data: `data/plugins.json` is the source of truth, this README is rendered
> L18: Each entry carries two orthogonal dimensions: `category` is the form factor (bundle, plugin, skill, theme, tool — w

## 星数曲线

```mermaid
xychart-beta
    title "dshworks/awesome-dsh-plugins 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-12-10", "2026-12-13", "2026-12-19"]
    y-axis "stars" 34 --> 40
    line [35, 36, 37, 38, 39, 39]
```

2026-11-20 35 → 2026-12-19 39（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ebe044429246` · [字段定义](../../DATASET.md)*
