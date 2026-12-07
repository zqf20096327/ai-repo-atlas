# PerryLink/dsh-plugin-guide

⭐ 74 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/dsh-plugin-guide) · [官网](https://www.npmjs.com/package/dsh-plugin-guide) · 个人维护 · 中文 README

**DSH 插件质量指南层：解释检查什么并路由到检查工具**

DeepSeek Harness（DSH）插件的指南层包：提供 ENTRY（可识别/安装/启动）、FLOW（装/配/用/升级/卸载）、BOOST（Cordis 实践）三层问题地图与证据规则，自身不做判定、不打分、不排名，检查交由 `dsh-standards` 执行。安装后向宿主 `skills` 服务注册一个按需加载的 agent 技能（SKILL.md + docs），只声明 `filesystem:read` 权限，无构建步骤。面向 DSH 插件开发者，作为社区指南使用，非官方认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ENTRY/FLOW/BOOST 三层问题地图与证据规则（static≠runtime，not-run≠pass）
- 向宿主注册按需加载的 agent 技能，不占常驻上下文
- 只做解释与路由，判定交由 dsh-standards 执行
- 无构建步骤，仅声明 filesystem:read 权限，不发起网络请求

## 适用场景

- 开发 DSH 插件前按三层清单自查该问什么问题
- 让 agent 审查插件前先了解检查项分工与证据规则
- 区分 recognized/static/not-run 与 pass 的措辞边界

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L33: `dsh-plugin-guide` 是 DSH 插件的**指南层**：它解释要检查什么、为什么重要，以及判定应该由哪个工具负责。安装后它向宿主注册一个按需加载的 agent 技能，技能正文就是 `SKILL.md`，其中的相对引
> L90: - **按需技能** —— `index.js` 读取 `SKILL.md`、剥掉 YAML frontmatter，以 `source: bundled` 与目录型 `resourceBase` 注册；技能只在被问到时进场，不占
> L210: |模型|不调用模型：技能文本由宿主注入上下文，无额外模型能力要求|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-plugin-guide 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-07"]
    y-axis "stars" 58 --> 75
    line [59, 65, 66, 67, 69, 70, 71, 72, 73, 74, 74]
```

2026-11-07 59 → 2026-12-07 74（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4957a6ee2e10` · [字段定义](../../DATASET.md)*
