# Luo-root/deep-code-review

⭐ 4 · JavaScript · MIT · 推送 2026-10-29 · [GitHub](https://github.com/Luo-root/deep-code-review) · [官网](https://github.com/Luo-root/deep-code-review) · 个人维护 · 中文 README

**证据驱动的多维代码审查 Agent skill：七维扫描与证伪闸门**

一个以 Agent Skills 规范（SKILL.md + references/ 目录布局）分发的代码审查 skill，供用户加载到自己的 Agent 中执行代码审查。提供快模式（回归判定）与全量模式（设计体检）两档，外加无基线的模块体检形态；机制包括七维审查、反驳一遍、规模扫描、证伪闸门、六级证据阶梯与按改动类型的 5 个 playbook。输出为七段式报告与维度覆盖表，每条结论须附证据并可被作者复核。仓库自带 evals/ 样本与评分护栏，工具脚本需 Node 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七维审查 + 扩展维度 + 反驳与规模扫描两遍
- 证伪闸门：每条候选结论先自证，答不上即降级或删除
- 5 个按改动类型（批处理/API/并发/迁移/配置）的 playbook
- evals/ 提供两份样本仓库与评分表的可复现评测护栏

## 适用场景

- 让 Agent 按七维审查 PR 或提交，判定能否合并
- 对无 PR 的目录/模块做无基线设计体检
- 团队用样本仓库评分表评估 skill 改动是否变好

## 场景标签

`代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L5:  证据驱动的多维代码审查 skill
> L114: 把仓库地址交给你的 Agent，让它自己装：
> L120: 装好之后直接用——`SKILL.md` 的 frontmatter 只有 `name` 与 `description`，按 Agent Skills 的目录布局都能加载。

## 星数曲线

```mermaid
xychart-beta
    title "Luo-root/deep-code-review 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-04 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `66cfa90f8f8a` · [字段定义](../../DATASET.md)*
