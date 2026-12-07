# PerryLink/dsh-plugin-guide

⭐ 74 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/dsh-plugin-guide) · [官网](https://www.npmjs.com/package/dsh-plugin-guide) · 个人维护 · 中文 README

**DSH 插件质量三层指南：教 agent 问对检查问题并路由到检查器**

作为 DSH 宿主的 agent 技能运行：安装后注册按需加载的 SKILL.md 与 docs 指南，内容为 ENTRY/FLOW/BOOST 三层问题地图、证据规则（static≠runtime、not-run≠pass）与检查路由；自身不做判定、不打分、不排名，检查执行交由 dsh-standards，规则文本在 dsh-plugin-spec。无构建步骤、无配置键、仅声明 filesystem:read 权限，不调用模型。要求宿主 DSH >=0.2.2-0 与 Node >=24.9.0。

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

- ENTRY/FLOW/BOOST 三层问题地图与证据规则
- 按需加载的 agent 技能，注册即 effect、卸载即撤销
- 检查路由到 dsh-standards，本包不做判定
- 纯文本技能，不调用模型、不发网络请求

## 适用场景

- 发布 DSH 插件前按三层清单自查
- 让 agent 解释插件检查项与证据要求
- 为团队规范插件 ENTRY/FLOW 检查流程

## 场景标签

`代码审查` `教程课程` · 领域:编码与开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0c76cb86733c` · [字段定义](../../DATASET.md)*
