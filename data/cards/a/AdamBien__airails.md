# AdamBien/airails

⭐ 76 · MIT · 推送 2026-11-27 · [GitHub](https://github.com/AdamBien/airails) · [官网](https://airails.dev) · 个人维护

**为 Java/Web 项目的编码代理安装开发约定技能包的向导**

提供面向现代 Java 25（CLI、MicroProfile 服务、AWS CDK IaC）与无依赖静态 Web 开发的开发约定，以 SKILLS.md/AGENTS.md 技能包形式发布。`airails` 向导一次性下载并安装技能包到 claude/vibe/kiro/copilot/codex/goose 等代理的技能目录，支持全局或项目级安装、技能分层组合（语言/语义/架构/技术/惯用/判断六层），并含 sbce 规约驱动工作流与迁移技能。安装需 JDK 25+，无 JDK 时可下载预打包 zip。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 claude、copilot、codex、goose 等 6 种代理的技能目录安装
- 技能按六层组合（语言/语义/架构/技术/惯用/判断），低层不与高层冲突
- 提供 java-server、web、migrations、fullstack 等 bundle 按栈分发
- 含 python-to-java、java-distiller 等代码迁移与重构技能

## 适用场景

- 给团队的开发代理统一安装 Java/Web 编码约定
- 遗留系统迁移时用 migration 技能恢复领域词汇并重构
- 用 sbce 规约驱动工作流从能力规约收敛代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Home of Spec-Driven BCE (**sbce.space**) — development conventions, SKILLS.md, and AGENTS.md for building modern Jav
> L7: The `airails` wizard selects, downloads, and installs released skill bundles in one shot — globally into the home di
> L18: `-list` lists the released bundles, `-help` the options; values take either form, `-project .` or `-project:.`. The

## 星数曲线

```mermaid
xychart-beta
    title "AdamBien/airails 星数(近 13 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 58 --> 77
    line [59, 60, 59, 63, 64, 65, 66, 67, 69, 71, 72, 76, 76]
```

2026-10-27 59 → 2026-11-29 76（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `acbc6c2fe6a7` · [字段定义](../../DATASET.md)*
