# brycewang-stanford/Auto-Empirical-Research-Skills

⭐ 5,428 · Stata · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/brycewang-stanford/Auto-Empirical-Research-Skills) · [官网](https://copaper.ai) · 组织维护 · 中文 README

**面向社科实证研究的 23,000+ AI Agent 技能策展库**

由斯坦福 REAP × StatsPAI 团队维护的实证研究技能策展库，将 78 个合集、1,151 个 skill 以子模块/vendor 形式收录进仓库，组织为选题→文献综述→数据获取→识别策略→估计建模→稳健性审计→表格图形→写作评审→降 AIGC 投稿的 9 阶段流水线，其中 7 个自研 skill 由数值 benchmark 与行为评测覆盖。技能以 SKILL.md 格式安装到 Claude Code / Codex 等 agent 的 skills 目录，支持插件市场安装或直接拷贝文件夹，并提供 aers-score 外部评分机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 78 个合集 / 1,151 个 skill 全部 vendor 进仓库，由 catalog/skills.json 跟踪
- 9 阶段端到端实证研究流水线，Paper-WorkFlow 元编排器串联
- Python / Stata / R 三栈计量估计（DID / RD / IV / SCM / DML）
- 含 benchmark 与 eval-harness 的信任面及外部记分板机制

## 适用场景

- 让 Claude Code / Codex 按自然语言自动调用社科计量分析 skill
- 按方法、阶段、语言筛选所需的实证研究技能
- 用 aers-score 给自己的 agent 在同一套基准上打分

## 场景标签

`模型评测` `精选清单` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L33: > ### 🚀 New here? Open the **Skill Search →** to filter all 1,151 skills by method, stage, language, and license. T
> L184: > **打开仓库 → 看见整座库。** 全部 **78 个合集 · 1,151 个 skill**，每一个都已 vendor 进本仓库，由 `catalog/skills.json` 跟踪。**⭐ = Stanford REAP

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/Auto-Empirical-Research-Skills 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 4690 --> 5495
    line [4849, 4869, 4757, 4955, 4986, 5001, 5009, 5014, 5019, 5028, 5044, 5051, 5060, 5075, 5083, 5093, 5097, 5108, 5157, 5168, 5181, 5191, 5198, 5363, 5389, 5428]
```

2026-11-01 4,849 → 2026-12-04 5,428（+579）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `3813e3943bb0` · [字段定义](../../DATASET.md)*
