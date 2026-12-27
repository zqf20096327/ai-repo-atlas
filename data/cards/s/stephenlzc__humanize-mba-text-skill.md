# stephenlzc/humanize-mba-text-skill

⭐ 65 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/stephenlzc/humanize-mba-text-skill) · 个人维护 · 中文 README

**帮 MBA 学生改写论文模板腔并守住事实与留痕合规**

面向中国 MBA/EMBA 毕业论文的表达层优化工具，以 Agent Skill 形式分发。核心是确定性 Python 脚本：66 类 TOML 正则加散文结构分析器检测 AI 模板腔，fact_guard 校验改写前后数字、引用、否定结论不被改动；内嵌 docx-trackdiff 生成 Word 原生修订稿并跑 7 项自检，输出 revision_log.jsonl 留痕与《AI 工具使用声明》草稿。文本检测仅依赖 Python ≥3.11 标准库，生成 .docx 需 lxml。不承诺通过任何 AIGC 检测，改写由用户接入的 Agent/LLM 完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 66 类正则规则加结构分析器的统一检测引擎，输出按句聚合的高风险标注与改写计划
- 事实锚点保真门拦截数字改值、引用丢失与否定结论反转
- 内嵌 docx-trackdiff 生成 Word 原生修订痕迹并自动跑 7 项机器自检
- 自动生成 revision_log.jsonl 留痕与 4 套 AI 使用声明模板

## 适用场景

- 改写论文里模板腔重的段落前先定位问题句
- 改写后校验百分比、样本量、文献引用没有被改动
- 生成带 Word 修订痕迹的稿件供导师逐条审阅
- 按学校要求起草 AI 工具使用声明或脚注披露

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L28: ## 安装与作为 Skill 加载
> L46: `SKILL.md` 中的 `name` 是 `humanize-mba-text`。为了让按目录名识别的宿主正确加载，建议把仓库软链为各宿主技能目录下的 `humanize-mba-text`（按你使用的宿主选择，把 `<...
> L7: 面向中国 MBA / EMBA 毕业论文的**表达层优化**工具：定位并改写文本里的模板腔、AI 套话与机械结构，同时用确定性脚本守住底线——**数字不能改、文献引用不能丢、否定结论不能反转**。

## 星数曲线

```mermaid
xychart-beta
    title "stephenlzc/humanize-mba-text-skill 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-19", "2026-12-27"]
    y-axis "stars" 62 --> 66
    line [63, 64, 65, 65]
```

2026-11-28 63 → 2026-12-27 65（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `e9cc09af9445` · [字段定义](../../DATASET.md)*
