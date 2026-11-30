# PerryLink/dsh-plugin-guide

⭐ 74 · Python · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/PerryLink/dsh-plugin-guide) · [官网](https://www.npmjs.com/package/dsh-plugin-guide) · 个人维护 · 中文 README

**DSH 插件质量三层指南：解释检查什么并路由判定**

DSH 插件生态的指南层包：以 ENTRY/FLOW/BOOST 三层问题清单解释插件质量检查什么、为什么重要，但不做判定、打分或认证，检查实际由 dsh-standards 执行，规则文本在 dsh-plugin-spec。安装后向宿主注册一个按需加载的 agent 技能（SKILL.md + docs/），不注册工具或命令，权限仅声明 filesystem:read，不调用模型。支持 npm/git/tarball 三种安装通道，0.3.x 旧线已标记 deprecated。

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

- ENTRY/FLOW/BOOST 三层地图：识别安装启动、装配用升级卸载、Cordis 实践
- 检查路由：判定归 dsh-standards，本包不产生 pass/fail
- 按需加载的 agent 技能，不占常驻上下文，不调用模型
- 注册为 Cordis effect，卸载即撤销；权限仅 filesystem:read

## 适用场景

- 开发 DSH 插件前按三层清单自查该检查什么
- 让 agent 解读插件质量三层问题并路由到检查工具
- 为插件质量结论确定证据规则（static≠runtime、not-run≠pass）

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L33: `dsh-plugin-guide` 是 DSH 插件的**指南层**：它解释要检查什么、为什么重要，以及判定应该由哪个工具负责。安装后它向宿主注册一个按需加载的 agent 技能，技能正文就是 `SKILL.md`，其中的相对引
> L90: - **按需技能** —— `index.js` 读取 `SKILL.md`、剥掉 YAML frontmatter，以 `source: bundled` 与目录型 `resourceBase` 注册；技能只在被问到时进场，不占
> L210: |模型|不调用模型：技能文本由宿主注入上下文，无额外模型能力要求|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-plugin-guide 星数(近 15 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 58 --> 75
    line [61, 62, 64, 65, 59, 65, 66, 67, 69, 70, 71, 72, 73, 74, 74]
```

2026-10-28 61 → 2026-11-30 74（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `aa6efcdcd06b` · [字段定义](../../DATASET.md)*
