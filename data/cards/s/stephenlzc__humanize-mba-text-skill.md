# stephenlzc/humanize-mba-text-skill

⭐ 65 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/stephenlzc/humanize-mba-text-skill) · 个人维护 · 中文 README

**给中文 MBA 论文去除 AI 模板腔的表达优化工具**

面向中国 MBA/EMBA 毕业论文的表达层优化工具：Python 脚本用 67 类 TOML 正则规则与结构分析器检测模板腔与 AI 套话，输出段落风险排行、逐句高风险标注与改写计划；实际的逐句改写由宿主 Agent（Claude Code/Codex 等）按报告完成，再由 fact_guard 脚本校验数字、引用与否定结论未被改动。内嵌 docx-trackdiff 生成 Word 原生修订稿，自动写留痕日志并生成《AI 工具使用声明》草稿。明确不承诺通过任何 AIGC 检测。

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

- 67 类正则规则 + 结构分析器的本地检测引擎，核心功能不依赖第三方包
- fact_guard 事实锚点保真校验：拦截数字改值、引用丢失、否定结论反转与新增编造数字
- 内嵌 docx-trackdiff 引擎生成 Word 原生 <w:ins>/<w:del> 修订稿并跑 7 项自检
- 自动生成 revision_log.jsonl 留痕与 4 套 AI 使用声明模板

## 适用场景

- 改写论文中模板腔重的段落，同时保住数字与引用
- 按高校要求生成 AI 工具使用声明与修改留痕
- 对比导师修改前后的 docx 并生成带修订痕迹的稿件
- 本地检测定位高密度模板段落，逐句交给 Agent 改写

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: 面向中国 MBA / EMBA 毕业论文的**表达层优化**工具：定位并改写文本里的模板腔、AI 套话与机械结构，同时用确定性脚本守住底线——**数字不能改、文献引用不能丢、否定结论不能反转**。
> L79: **注意：Python 脚本只做检测定位，不会自动改写句式。** 直接跑 `detect_ai_patterns.py` 得到的是报告和建议；`feedback_generator.py --apply` 只清理空格等机械格式，不
> L83: > 「帮我把这篇论文（文件路径：xxx.docx / xxx.txt）的 AI 腔去掉，改完把全文给我；数字、引用、图表编号不能变。」

## 星数曲线

```mermaid
xychart-beta
    title "stephenlzc/humanize-mba-text-skill 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-19", "2026-12-28"]
    y-axis "stars" 63 --> 66
    line [64, 65, 65]
```

2026-11-29 64 → 2026-12-28 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `8686adb28cfe` · [字段定义](../../DATASET.md)*
