# cherywsu/geo-site-audit

⭐ 10 · MIT · 推送 2026-12-26 · [GitHub](https://github.com/cherywsu/geo-site-audit) · 个人维护 · 中文 README

**给网站主做 AI 搜索可见度审计的 Gemini 技能**

一套纯 Markdown 编写的 SKILL.md 格式技能，上传到 Google Gemini 后粘贴网站 URL，由 Gemini 通过实时搜索核查公开证据，输出 0-100 GEO 分、A+ 至 F 评级、数据置信度百分比、Top 5 商业快赢建议与人工核验清单。评分按 Local/SME、电商、B2B/SaaS、创作者四种商业模式自动调整六支柱权重；无法访问的项（原始 HTML schema 等）标记为 Manual Check Needed 并降低置信度。MIT 许可，不含可执行脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Markdown 结构，专为 Gemini Chat 环境兼容设计，无脚本执行限制问题
- 基于 Gemini 实时搜索的证据优先审计，标注 Manual Check Needed 与数据置信度百分比
- 按四种商业模式自动调整六支柱评分权重
- 支持英文与繁体中文/粤语输出，提供中英文示例提示词

## 适用场景

- 给企业官网做 AI 搜索可见度体检并获取改善建议
- 按商业模式检查网站在生成式引擎中的引用与收录状况
- 在投入工程改造前先完成人工核验清单确认审计结论

## 场景标签

 · 领域:营销/SEO-AI 搜索优化

## 证据(README 行号)

> L5: An evidence-based **Generative Engine Optimization (GEO)** website audit skill built specifically for **Google Gemin
> L22: 4. **Pure Markdown for Gemini Chat Compatibility:** Built strictly with Markdown instructions and reference rubrics

## 星数曲线

```mermaid
xychart-beta
    title "cherywsu/geo-site-audit 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-28 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6d2c0844fba0` · [字段定义](../../DATASET.md)*
