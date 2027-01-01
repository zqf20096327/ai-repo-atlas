# stephenlzc/humanize-mba-text-skill

⭐ 65 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/stephenlzc/humanize-mba-text-skill) · 个人维护 · 中文 README

**给中国 MBA 学生去除论文 AI 模板腔并保真改说的工具**

面向中文 MBA/EMBA 毕业论文的表达层优化工具，以 Agent Skill 形式加载：本地规则引擎（67 类 TOML 正则规则加结构分析器）定位模板腔并给出逐句改写建议，实际改写由宿主 Agent 完成后经事实锚点校验脚本拦截数字改动、引用丢失与否定结论反转。内嵌 docx-trackdiff 引擎生成 Word 原生修订稿，并自动产出改写留痕日志与《AI 使用声明》草稿。README 明确 ai_score 是本地启发式分，不代表知网等平台检测结果；核心检测功能不依赖第三方 Python 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事实锚点保真门：比对百分比、金额、年份、引用编号与否定结论是否被改
- 内嵌 docx-trackdiff 生成 Word 原生修订痕迹，生成后自动跑 7 项自检
- 自动生成 revision_log.jsonl 留痕与 4 套可自定义的 AI 使用声明模板
- 基于 100 篇人类论文做阴性误报校准（v2.6），阈值 high≥25/medium≥15

## 适用场景

- 论文改写前后校验数字、引用和否定结论没有被改坏
- 生成 Word 修订稿让导师逐条接受或拒绝改动
- 按学校要求起草 AI 工具使用声明与修改留痕记录
- 定位论文里模板腔重的段落优先复核

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: 面向中国 MBA / EMBA 毕业论文的**表达层优化**工具：定位并改写文本里的模板腔、AI 套话与机械结构，同时用确定性脚本守住底线——**数字不能改、文献引用不能丢、否定结论不能反转**。
> L81: - **Word 原生修订稿（深度集成 `docx-trackdiff`）**：本仓库直接内嵌了 `docx-trackdiff` v1.0.0 引擎（`scripts/vendor/docx_trackdiff/`，MIT 协议
> L135: **注意：Python 脚本只做检测定位，不会自动改写句式。** 直接跑 `detect_ai_patterns.py` 得到的是报告和建议；`feedback_generator.py --apply` 只清理空格等机械格式，

## 星数曲线

```mermaid
xychart-beta
    title "stephenlzc/humanize-mba-text-skill 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-19", "2027-01-01"]
    y-axis "stars" 63 --> 66
    line [64, 65, 65]
```

2026-12-03 64 → 2027-01-01 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `0afda0de94ca` · [字段定义](../../DATASET.md)*
