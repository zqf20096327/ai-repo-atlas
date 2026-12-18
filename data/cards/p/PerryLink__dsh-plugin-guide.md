# PerryLink/dsh-plugin-guide

⭐ 75 · JavaScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/PerryLink/dsh-plugin-guide) · [官网](https://www.npmjs.com/package/dsh-plugin-guide) · 个人维护 · 中文 README

**DSH 插件质量指南：三层问题清单与检查路由**

DSH（DeepSeek Harness）插件的指南层包，向宿主注册一个按需加载的 agent 技能（SKILL.md + docs/），内容为 ENTRY/FLOW/BOOST 三层问题地图、宿主版本差异说明与证据规则。它自身不做判定、不打分、不排名，把实际检查路由到 dsh-standards、规则文本路由到 dsh-plugin-spec、构建脚手架路由到 dsh-primer。无构建步骤，无配置键，权限仅声明 filesystem:read，不调用模型。提供 npm/git/tarball 三种安装通道与五语文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ENTRY/FLOW/BOOST 三层问题地图与分工表
- 证据规则：static≠runtime、not-run≠pass，PASS 需命令/产物/环境/日期
- 向宿主注册按需加载技能，仅声明 filesystem:read 权限，不发网络请求
- npm/git/tarball 三种安装通道，无构建步骤

## 适用场景

- 开发 DSH 插件前按三层清单自查质量
- 让 agent 按指南解释某插件的 ENTRY/FLOW 检查该怎么做
- 查找插件检查器与规则文本应归属哪个工具

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L33: `dsh-plugin-guide` 是 DSH 插件的**指南层**：它解释要检查什么、为什么重要，以及判定应该由哪个工具负责。安装后它向宿主注册一个按需加载的 agent 技能，技能正文就是 `SKILL.md`，其中的相对引
> L99: - **按需技能** —— `index.js` 读取 `SKILL.md`、剥掉 YAML frontmatter，以 `source: bundled` 与目录型 `resourceBase` 注册；技能只在被问到时进场，不占
> L219: |模型|不调用模型：技能文本由宿主注入上下文，无额外模型能力要求|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-plugin-guide 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-10", "2026-12-18"]
    y-axis "stars" 69 --> 76
    line [70, 71, 72, 73, 74, 75, 75]
```

2026-11-19 70 → 2026-12-18 75（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `12b6298c1b4f` · [字段定义](../../DATASET.md)*
