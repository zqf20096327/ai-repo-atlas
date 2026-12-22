# PerryLink/dsh-plugin-guide

⭐ 75 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-plugin-guide) · [官网](https://www.npmjs.com/package/dsh-plugin-guide) · 个人维护 · 中文 README

**DSH 插件质量指南层：向 agent 注册三层问题清单技能**

面向 DSH（DeepSeek Harness）插件开发者的社区指南包，以 agent 技能形式安装：核心是 ENTRY（识别/安装/启动）、FLOW（装/配/用/升级/卸载）、BOOST（Cordis 实践）三层问题地图与证据规则。它自身不做判定、不打分、不排名，检查路由到 dsh-standards，规则文本在 dsh-plugin-spec。安装即向宿主 skills 服务注册按需加载的 SKILL.md，只声明 filesystem:read 权限，无网络请求；0.3.x 旧线已标 deprecated，构建/脚手架能力在 dsh-primer。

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

- ENTRY/FLOW/BOOST 三层地图与证据规则（static≠runtime、not-run≠pass）
- 以 agent 技能形式注册，按需加载、不占常驻上下文
- npm/git/tarball 三通道安装，卸载即撤销注册
- 五语文档与程序化生成的配图脚本

## 适用场景

- 发布 DSH 插件前按三层清单自查质量问题
- 让 agent 解释某条 ENTRY/FLOW 检查的含义与证据要求
- 了解 DSH 宿主版本差异与插件扩展形态

## 场景标签

 · 领域:开发者工具/插件生态指南

## 证据(README 行号)

> L33: `dsh-plugin-guide` 是 DSH 插件的**指南层**：它解释要检查什么、为什么重要，以及判定应该由哪个工具负责。安装后它向宿主注册一个按需加载的 agent 技能，技能正文就是 `SKILL.md`，其中的相对引
> L99: - **按需技能** —— `index.js` 读取 `SKILL.md`、剥掉 YAML frontmatter，以 `source: bundled` 与目录型 `resourceBase` 注册；技能只在被问到时进场，不占
> L219: |模型|不调用模型：技能文本由宿主注入上下文，无额外模型能力要求|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-plugin-guide 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-10", "2026-12-22"]
    y-axis "stars" 70 --> 76
    line [71, 72, 73, 74, 75, 75]
```

2026-11-23 71 → 2026-12-22 75（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `feedfc1233d9` · [字段定义](../../DATASET.md)*
