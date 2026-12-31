# vacacia/code-review

⭐ 3 · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/vacacia/code-review) · 个人维护 · 中文 README

**让 LLM 代码审查收敛的方法论与 Claude Code 技能**

该仓库提出解释 LLM 代码审查为何不断产生新发现的理论：不可达路径假设与防御性补丁引入熵导致发散循环。给出两个公式化筛选机制——Hoare 式契约检查 {P} C {Q} 与期望值检查 p(x)·L(x)>K，将发现判定为 Fix/Redesign/Drop。核心产物是 SKILL.md，要求用户在 Project Calibration 表中积累本项目的隐性假设与审查先例，仓库本身不附带他人项目案例。通过 npx skills 命令安装，另附英文与中文文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 契约检查 {P} C {Q}：不在真实前置条件内或不变量仍成立则丢弃发现
- 期望值检查 p(x)·L(x)>K：按风险收益决定修复或拒绝
- 归纳 4 类 LLM 审查者系统性偏差（P/Q/p/K 失真）
- Project Calibration 表要求用户自行积累项目审查先例

## 适用场景

- 收敛 AI 代码审查中反复出现的新 P0/P1 发现
- 过滤 SAST、linters 与自动 PR bot 的静态扫描告警
- 评估提示词工程中特例规则的净复杂度代价

## 场景标签

`代码审查` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Why LLM code review never stops finding "bugs" — and two formulas to make it converge.**
> L105: npx skills add vacacia/code-review

## 星数曲线

```mermaid
xychart-beta
    title "vacacia/code-review 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d370c0489841` · [字段定义](../../DATASET.md)*
